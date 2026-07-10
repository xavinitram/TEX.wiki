# Language Basics

This page covers the full syntax of TEX: types, variables, operators, control flow, and loops. It's the reference you'll want to keep open while writing anything non-trivial.

---

## Comments

```c
// Single-line comment

/* Multi-line
   comment */
```

---

## Variables

Declare with a type keyword followed by a name, an optional initializer, and a semicolon:

```c
float x = 0.5;
int count = 3;
vec3 color = vec3(1.0, 0.0, 0.0);
vec4 pixel = vec4(0.2, 0.4, 0.6, 1.0);
string label = "hello";
```

Variables must be declared before use. Re-declaring the same name in the same scope is an error.

Valid identifiers: letters, digits, underscores. Must start with a letter or underscore.

### Reserved names

These names are pre-defined as built-in variables and cannot be declared:

`ix`, `iy`, `iw`, `ih`, `u`, `v`, `px`, `py`, `fi`, `fn`, `ic`, `PI`, `TAU`, `E`

See [Built-in Variables](Language-Basics#built-in-variables) below.

---

## Types overview

| Type | Description |
|------|-------------|
| `float` | Scalar floating-point — per-pixel tensor |
| `int` | Integer — per-pixel tensor (stored as float internally) |
| `vec3` | 3-component vector (RGB, XYZ) |
| `vec4` | 4-component vector (RGBA, XYZW) |
| `mat3` | 3×3 matrix — **internal computation only** |
| `mat4` | 4×4 matrix — **internal computation only** |
| `string` | Text — scalar, not per-pixel |
| `T[]` | Fixed-size array of any element type |

Full details in [Type Reference](Type-Reference).

---

## Operators

### Arithmetic

| Operator | Meaning |
|----------|---------|
| `+` | Addition / concatenation (strings) |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulo |

All arithmetic operators work element-wise on vectors. A scalar operand broadcasts to all channels:

```c
vec3 darker = @image * 0.5;      // scalar * vec3 → vec3
vec4 shifted = @image + 0.1;     // scalar added to all channels
vec3 clamped = clamp(@image, 0.0, 1.0);
```

### Comparison

`==`, `!=`, `<`, `>`, `<=`, `>=`

Return a float (0.0 for false, 1.0 for true). String comparisons return 0.0/1.0 as well.

### Logical

| Operator | Meaning |
|----------|---------|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `!` | Logical NOT |

### Ternary

```c
float result = (x > 0.5) ? 1.0 : 0.0;
```

Works per-pixel. Both branches execute and results are selected by condition.

### Compound assignment

```c
x += 1.0;   // x = x + 1.0
x -= 0.5;
x *= 2.0;
x /= 4.0;
x++;        // x = x + 1
x--;        // x = x - 1
```

These work on any numeric variable, including arrays and vectors.

---

## Channel access and swizzles

Access individual channels of `vec3`/`vec4` values with dot notation:

```c
float r = @image.r;   // red channel → float
float g = @image.g;
float b = @image.b;
float a = @image.a;

// Position aliases
float x = point.x;
float w = point.w;
```

Multi-channel swizzles select or reorder channels:

```c
vec3 rgb  = @image.rgb;    // all three → vec3
vec4 full = @image.rgba;   // all four → vec4
vec3 flip = @image.bgr;    // reversed channels → vec3
vec4 rev  = @image.abgr;   // reversed with alpha first → vec4
```

Two-channel swizzles are supported: `.rg`, `.rb`, `.gb`, `.xy`, `.xz`, `.yz`, etc.

### Channel assignment

You can write to individual channels of an output binding:

```c
@OUT.r = luma(@image);   // set red channel only
@OUT.g = 0.5;
@OUT.b = 1.0;
```

---

## Control flow

### if / else

```c
if (luma(@image) > 0.5) {
    @OUT = vec3(1.0, 0.8, 0.2);  // bright pixels
} else {
    @OUT = @image;                // dark pixels
}
```

**Important:** TEX's `if/else` is **fully vectorized**. Both branches execute on all pixels simultaneously. The condition selects results per-pixel via `torch.where`. There is no per-pixel branching — it's a blend selection.

This means:
- Both branches must be type-compatible
- Side effects in both branches are merged, not skipped
- It's fast — don't avoid `if/else` for performance reasons

Omitting the `else` is allowed:

```c
float val = 0.0;
if (condition) {
    val = 1.0;
}
// val is 1.0 where condition is true, 0.0 where false
```

### Ternary as shorthand

```c
float result = (x > 0.5) ? x : 1.0 - x;
```

Equivalent to a one-variable if/else. Same vectorization rules apply.

### for loops

```c
float sum = 0.0;
for (int i = 0; i < 5; i++) {
    sum += fetch(@image, ix + i - 2, iy).r;
}
```

Rules:
- Loop variable must be `int`
- Bounds must be deterministic at compile time (constants or parameters)
- Maximum **1024 iterations** (compiler enforces this)
- Each iteration runs as a full per-pixel tensor operation — efficient, not slow

Common pattern — box blur:

```c
i$radius = 2;
vec4 total = vec4(0.0, 0.0, 0.0, 0.0);
float count = 0.0;

for (int dy = -$radius; dy <= $radius; dy++) {
    for (int dx = -$radius; dx <= $radius; dx++) {
        total += fetch(@image, ix + dx, iy + dy);
        count += 1.0;
    }
}
@OUT = total / count;
```

---

## Functions

Pull repeated logic into your own function. TEX uses C-style syntax: a return type, a name, typed arguments, and a body that `return`s a value.

```c
float remap(float x, float lo, float hi) {
    return (x - lo) / (hi - lo);
}

@OUT = vec3(remap(luma(@image), 0.2, 0.8));   // stretch mid-tones
```

Functions can take and return any TEX type (`float`, `vec3`, `mat3`, …), and you can define as many as you like above the code that uses them.

### Recursion works too

A function can call itself — useful for fractals and subdivision:

```c
// fbm-style noise as a recursive function; depth = octave count
float fractal(float x, float y, float amp, float freq, int depth) {
    if (depth <= 0) { return 0.0; }
    return perlin(x * freq, y * freq) * amp
         + fractal(x, y, amp * 0.5, freq * 2.0, depth - 1);
}

@OUT = vec3(fractal(u, v, 0.5, 4.0, 5) * 0.5 + 0.5);
```

Keep the depth bounded (a base case that stops) — TEX evaluates every pixel through the whole call, so a runaway recursion is as expensive as a runaway loop. There are ready-made examples in `examples/recursive_fractal.tex` and `examples/recursive_subdivision.tex`.

---

## Built-in variables

These are pre-defined in every TEX program that processes images or latents.

| Variable | Type | Description |
|----------|------|-------------|
| `u` | float | Normalized X coordinate, 0.0 (left) → 1.0 (right) |
| `v` | float | Normalized Y coordinate, 0.0 (top) → 1.0 (bottom) |
| `ix` | float | Pixel X coordinate, 0 → width-1 |
| `iy` | float | Pixel Y coordinate, 0 → height-1 |
| `iw` | float | Image width in pixels |
| `ih` | float | Image height in pixels |
| `fi` | float | Frame/batch index, 0 → B-1 (per-pixel — each pixel knows its frame) |
| `fn` | float | Total frames/batch count (scalar) |
| `ic` | float | Latent channel count (4 for SD1.5/SDXL, 16 for SD3, 0 for non-latent) |
| `PI` | float | 3.14159… |
| `E` | float | 2.71828… |

**Gotcha:** `v` (normalized Y) is always defined. Declaring `float v = ...;` will raise a "variable already declared" error. Use `val`, `value`, or any other name instead. Same for all other built-ins.

---

## Constructors and casts

### Vector constructors

```c
vec3(x, y, z)          // three floats
vec3(1.0)              // broadcast scalar → vec3(1.0, 1.0, 1.0)

vec4(r, g, b, a)       // four floats
vec4(rgb_vec, 1.0)     // vec3 + alpha
vec4(0.5)              // broadcast → all channels 0.5
```

### Casts

```c
float f = float(some_int);
int   n = int(some_float);
string s = string(42.0);    // → "42"
```

Use `str()`, `to_int()`, `to_float()` for safe numeric↔string conversion (see [Working with Strings](Working-with-Strings)).

---

## Semicolons

Every statement ends with a semicolon. Forgetting one is the most common syntax error.

```c
float x = 0.5;   // ✓
float x = 0.5    // ✗ — missing semicolon
```

---

## Next

- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters) — `@` bindings and `$` parameters
- [Type Reference](Type-Reference) — promotion rules, type inference
- [Function Reference](Function-Reference) — all 124 built-in functions
