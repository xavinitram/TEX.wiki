# Type Reference

TEX is statically typed: every variable, expression, and function call has a known type at compile time. This page documents all types, how promotion works, and what you can assign to outputs.

---

## Scalar types

### `float`

A per-pixel floating-point value. This is the default numeric type in TEX.

```c
float brightness = luma(@image);
float dist = sqrt((u - 0.5) * (u - 0.5) + (v - 0.5) * (v - 0.5));
```

Stored as a `[B, H, W]` tensor under the hood. Operations are vectorized across all pixels simultaneously.

**Output:** Produces a **MASK** output socket.

### `int`

A per-pixel integer value. Stored internally as a float tensor with integer values. Promotes to `float` implicitly.

```c
int n = 5;
int idx = 0;
for (int i = 0; i < n; i++) {
    idx++;
}
```

**Output:** Produces an **INT** output socket. Scalars are reduced to a single Python `int` via mean.

### Type promotion: int -> float

When you mix `int` and `float`, the `int` promotes to `float`:

```c
int n = 3;
float f = 0.5;
float result = n + f;   // n promotes to float -> 3.0 + 0.5
```

---

## Vector types

### `vec2`

A 2-component vector. Used for UV coordinates, 2D directions, and as the return type of `sincos()`, `curl()` (2D), and `.xy`/`.rg` swizzles.

```c
vec2 uv     = vec2(u, v);
vec2 offset = vec2(0.01, -0.02);
vec2 sc     = sincos(angle);    // vec2(sin, cos)
```

Constructors:
- `vec2(x, y)`  --  two explicit values
- `vec2(scalar)`  --  broadcast: `vec2(0.5)` = `vec2(0.5, 0.5)`

**Output:** Produces an **IMAGE** output socket (auto-padded to 3 channels).

### `vec3`

A 3-component vector. Typically represents RGB color, but can hold any 3D data.

```c
vec3 red    = vec3(1.0, 0.0, 0.0);
vec3 color  = @image.rgb;
vec3 normal = normalize(vec3(nx, ny, nz));
```

Constructors:
- `vec3(x, y, z)`  --  three explicit values
- `vec3(scalar)`  --  broadcast: `vec3(0.5)` = `vec3(0.5, 0.5, 0.5)`

**Output:** Produces an **IMAGE** output socket.

### `vec4`

A 4-component vector. Typically RGBA. Also the type of all sampling functions.

```c
vec4 pixel  = @image;
vec4 result = vec4(r, g, b, 1.0);
vec4 sample = fetch(@image, ix + 1, iy);
```

Constructors:
- `vec4(x, y, z, w)`  --  four explicit values
- `vec4(vec3, w)`  --  vec3 + alpha
- `vec4(scalar)`  --  broadcast
- `vec4(x, y)` is **not** valid  --  use all 4 args or the broadcast form

**Output:** Produces an **IMAGE** socket normally. Produces a **LATENT** socket when any input to the node is a LATENT tensor.

### Promotion: float -> vec2 -> vec3 -> vec4

Scalars and smaller vectors automatically promote to larger vector shapes:

```c
vec3 result = @image * 0.5;    // 0.5 broadcasts to vec3(0.5, 0.5, 0.5)
vec4 bright = @image + 0.1;    // adds 0.1 to all channels
vec3 from2  = some_vec2;       // vec2 promotes to vec3 with z = 0.0
```

### Promotion: vec2 -> vec3

`vec2` promotes to `vec3` with zero-padding:

```c
vec3 result = some_vec2;   // z becomes 0.0
```

### Promotion: vec3 -> vec4

`vec3` promotes to `vec4` with alpha = 1.0 when required:

```c
vec4 result = some_vec3;   // alpha becomes 1.0
```

### Demotion: vec4 -> vec3

Only via explicit swizzle  --  there is no implicit demotion:

```c
vec3 rgb = @image.rgb;     // explicit  --  drops alpha
// vec3 x = some_vec4;    // ✗  --  type error
```

---

## String type

`string` is a scalar text value  --  **not** per-pixel. String operations execute once per program invocation, not per pixel.

```c
string filename = @prefix + "_output.png";
@OUT = sanitize_filename(filename);
```

**Output:** Produces a **STRING** output socket.

**No implicit coercion:** Strings do not automatically convert to numbers or vice versa. Use explicit conversion:
- `str(x)`  --  number to string
- `to_float(s)`  --  string to float
- `to_int(s)`  --  string to int

See [Working with Strings](Working-with-Strings) for full coverage.

---

## Array types

Fixed-size arrays of any element type.

```c
float arr[5];                          // float array, zero-initialized
vec4 samples[9];                       // vec4 array, zero-initialized
string tags[] = {"a", "b", "c"};      // string array, initialized
float values[] = {1.0, 2.0, 3.0};     // float array, initialized
```

- Element types: `float`, `int`, `vec2`, `vec3`, `vec4`, `string`
- Maximum **1024 elements**
- Arrays are always fixed size  --  you cannot resize them
- Out-of-bounds access is **clamped**, not an error

See [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices) for full coverage.

---

## Matrix types

`mat3` (3×3) and `mat4` (4×4) matrices for color transforms and linear algebra.

```c
mat3 m = mat3(1.0);    // 3×3 scaled identity
mat4 t = mat4(1.0);    // 4×4 scaled identity
```

**Restriction:** Matrices are **internal computation only**. They cannot be assigned to output bindings (`@OUT = mat` is a compile error). Use them to transform vectors and output the result:

```c
mat3 xform = mat3(a, b, c, d, e, f, g, h, i);
@OUT = xform * @image.rgb;   // apply transform, output vec3
```

See [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices) for full coverage.

---

## Promotion summary

| From | To | How |
|------|----|-----|
| `int` | `float` | Implicit, always |
| `float` | `vec2` | Broadcast to all channels |
| `float` | `vec3` | Broadcast to all channels |
| `float` | `vec4` | Broadcast to all channels |
| `vec2` | `vec3` | Zero-pads z = 0.0 |
| `vec3` | `vec4` | Adds alpha = 1.0 |
| `vec4` | `vec3` | Via `.rgb` swizzle **only** |
| `vec3` | `vec2` | Via `.xy` / `.rg` swizzle **only** |
| `string` | any numeric | Via `to_float()` / `to_int()` **only** |
| any numeric | `string` | Via `str()` **only** |

---

## Output type inference table

When you write to `@name`, TEX infers the ComfyUI output type:

| Assigned TEX type | ComfyUI type | Notes |
|-------------------|-------------|-------|
| `vec2` | IMAGE | Auto-padded to 3 channels |
| `vec3` | IMAGE | RGB, `[B,H,W,3]` |
| `vec4` | IMAGE | Alpha is dropped to 3 channels |
| `vec4` | LATENT | Only when a LATENT input is connected |
| `float` | MASK | `[B,H,W]` |
| `int` | INT | Reduced to scalar |
| `string` | STRING |  --  |
| none / error | IMAGE | Fallback |

---

## What cannot be an output

- `mat3` / `mat4`  --  compile error
- Arrays  --  compile error (assign the relevant element instead)

---

## Related pages

- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)  --  how sockets are created
- [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices)  --  deep dive on vec/array/mat
- [Working with Strings](Working-with-Strings)  --  string type in practice
