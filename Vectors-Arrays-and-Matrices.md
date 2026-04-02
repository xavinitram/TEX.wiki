# Vectors, Arrays, and Matrices

This page covers `vec2`, `vec3`, `vec4`, fixed-size arrays, and matrices (`mat3`, `mat4`)  --  including how to use them effectively in image processing.

---

## Vectors

### `vec2`, `vec3`, and `vec4`

Vectors are the primary image data type. `vec2` holds two channels (UV, XY), `vec3` holds three (typically RGB), `vec4` holds four (RGBA).

```c
vec2 uv     = vec2(u, v);               // 2D coordinate
vec3 color  = vec3(1.0, 0.0, 0.0);     // pure red
vec4 pixel  = vec4(0.2, 0.4, 0.6, 1.0);
vec3 gray   = vec3(0.5);               // broadcast -> vec3(0.5, 0.5, 0.5)
```

The promotion chain is `float -> vec2 -> vec3 -> vec4` with zero-padding between sizes.

### Channel access

Use `.r`, `.g`, `.b`, `.a` (color) or `.x`, `.y`, `.z`, `.w` (position)  --  they are equivalent:

```c
float red   = color.r;
float green = color.g;
float blue  = color.b;
float alpha = pixel.a;

float x = point.x;    // same as .r
float w = point.w;    // same as .a
```

### Swizzles

Select or reorder multiple channels at once:

```c
vec3 rgb  = pixel.rgb;    // drop alpha -> vec3
vec4 full = pixel.rgba;   // identity -> vec4
vec3 flip = pixel.bgr;    // reverse RGB -> vec3
vec4 rev  = pixel.abgr;   // reverse with alpha first -> vec4

// 2-channel swizzles -> vec2
vec2 uv = pixel.rg;       // first two channels
// rg, rb, ra, gr, gb, ga, br, bg, ba, ar, ag, ab
// xy, xz, xw, yx, yz, yw, zx, zy, zw, wx, wy, wz
```

Multi-channel assignment is also supported:
```c
vec4 c = vec4(0.0);
c.rgb = vec3(1.0, 0.5, 0.25);   // set RGB, preserve alpha
c.xy = vec2(0.5, 0.8);          // set first two channels
```

### Arithmetic

All operations are element-wise. A scalar broadcasts to all channels:

```c
vec3 darker = color * 0.5;          // scale all channels
vec3 sum    = colorA + colorB;      // add per-channel
vec3 blend  = lerp(a, b, 0.5);     // linear interpolate
float mag   = length(direction);   // vector magnitude (-> float)
float d     = dot(a, b);           // dot product (-> float)
vec3 norm   = normalize(direction); // unit vector
vec3 ref    = reflect(incident, normal);  // reflection
```

---

## Fixed-size arrays

Arrays hold a fixed number of elements of one type. Use them for collecting neighbor samples, sorting, and reducing.

### Declaration

```c
// Explicit size, zero-initialized
float arr[5];
int   indices[10];
vec3  samples[9];

// Initializer list (size inferred)
float values[]  = {1.0, 2.0, 3.0};
string tags[]   = {"cherry", "apple", "banana"};
vec3 palette[]  = {vec3(1,0,0), vec3(0,1,0), vec3(0,0,1)};

// Copy from another array
float copy[5] = arr;
```

Maximum array size: **1024 elements**.

### Element access

```c
float x   = arr[2];     // read (0-indexed)
arr[0]    = 1.0;        // write
arr[i]    = value;      // per-pixel indexing
```

Out-of-bounds indices are **clamped**  --  `arr[-1]` reads `arr[0]`, `arr[100]` on a 5-element array reads `arr[4]`. No runtime errors.

### Array functions

| Function | Returns | Description |
|----------|---------|-------------|
| `sort(arr)` | same array type | Ascending sort (per-channel for vec, alphabetical for strings) |
| `reverse(arr)` | same array type | Reverse order |
| `arr_sum(arr)` | element type | Sum of all elements |
| `arr_min(arr)` | element type | Minimum element |
| `arr_max(arr)` | element type | Maximum element |
| `arr_avg(arr)` | element type | Mean of all elements |
| `median(arr)` | element type | Median element |
| `len(arr)` | float | Array length |
| `join(arr, sep)` | string | Join string array with separator |

For vec3/vec4 arrays, `arr_sum`, `arr_min`, `arr_max`, `arr_avg`, and `median` operate per-channel.

### Typical pattern  --  loop population

```c
float samples[5];
for (int i = 0; i < 5; i++) {
    samples[i] = fetch(@image, ix + i - 2, iy).r;
}
samples = sort(samples);
float med = samples[2];    // median of 5  --  index 2 for 0-indexed 5-element array
```

---

## Median filter recipes

### 3×3 median filter  --  channel arrays

```c
float r[9];
float g[9];
float b[9];
int idx = 0;

for (int dy = -1; dy <= 1; dy++) {
    for (int dx = -1; dx <= 1; dx++) {
        vec3 s = fetch(@image, ix + dx, iy + dy);
        r[idx] = s.r;
        g[idx] = s.g;
        b[idx] = s.b;
        idx++;
    }
}

r = sort(r);
g = sort(g);
b = sort(b);

@OUT = vec3(r[4], g[4], b[4]);   // index 4 = median of 9
```

### 3×3 median filter  --  vec3 array (cleaner)

```c
vec3 samples[9];
int idx = 0;
for (int dy = -1; dy <= 1; dy++) {
    for (int dx = -1; dx <= 1; dx++) {
        samples[idx] = fetch(@image, ix + dx, iy + dy);
        idx++;
    }
}
@OUT = median(samples);
```

`median()` on a vec3 array computes the median per-channel  --  same result, much less code.

### String array example

```c
string tags[] = {"cherry", "apple", "banana"};
tags = sort(tags);
@OUT = join(tags, ", ");    // "apple, banana, cherry"
```

---

## Matrices

`mat3` and `mat4` are 3×3 and 4×4 matrices for linear algebra and color transforms. They are **internal computation only**  --  you cannot output a matrix to a `@name` socket.

### Constructors

```c
// Scaled identity (1 argument)
mat3 identity = mat3(1.0);        // [[1,0,0],[0,1,0],[0,0,1]]
mat4 m4 = mat4(2.0);              // scaled 4×4 identity

// Full specification  --  row-major order (9 or 16 args)
mat3 m = mat3(
    a, b, c,
    d, e, f,
    g, h, i
);
mat4 t = mat4(
    a, b, c, d,
    e, f, g, h,
    i, j, k, l,
    m, n, o, p
);
```

### Matrix operations

| Expression | Result | Description |
|------------|--------|-------------|
| `mat * vec` | vec | Matrix-vector multiply (transform) |
| `mat * mat` | mat | Matrix-matrix multiply (chain) |
| `scalar * mat` | mat | Element-wise scale |
| `mat * scalar` | mat | Element-wise scale |
| `mat + mat` | mat | Element-wise addition |
| `mat - mat` | mat | Element-wise subtraction |
| `vec * mat` | error | Use `transpose(mat) * vec` |

### Matrix functions

| Function | Returns | Description |
|----------|---------|-------------|
| `transpose(m)` | mat | Transpose |
| `determinant(m)` | float | Scalar determinant |
| `inverse(m)` | mat | Matrix inverse |

### Color transform example

```c
// sRGB to XYZ color space transform
mat3 srgb_to_xyz = mat3(
    0.4124564, 0.3575761, 0.1804375,
    0.2126729, 0.7151522, 0.0721750,
    0.0193339, 0.1191920, 0.9503041
);

vec3 xyz = srgb_to_xyz * @image.rgb;
@OUT = inverse(srgb_to_xyz) * xyz;   // roundtrip back to sRGB
```

### Restrictions

- Matrices cannot be assigned to `@OUT` or any output binding
- Cannot be used as array element types
- Channel access (`.r`, `.rgb`) is not valid on matrices

---

## Related pages

- [Working with Images](Working-with-Images)  --  practical image recipes
- [Function Reference](Function-Reference)  --  all array/matrix function signatures
- [Type Reference](Type-Reference)  --  promotion rules
