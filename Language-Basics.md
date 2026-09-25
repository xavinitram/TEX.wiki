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

`ix`, `iy`, `iw`, `ih`, `u`, `v`, `px`, `py`, `fi`, `fn`, `ic`, `frame`, `fps`, `time`, `PI`, `TAU`, `E`

`frame`, `fps`, and `time` are the **host timeline** — they read `0` under ComfyUI (which has no
playhead), so use `fi`/`fn` for batch position instead. They're hard-reserved anyway, so an old
program declaring its own `float time = ...;` needs renaming. `$time` — a *parameter* — is
unaffected; the `$` sigil keeps it distinct from the `time` builtin.

See [Built-in Variables](Language-Basics#built-in-variables) below.

**Function names can be reserved too.** A handful of stdlib names — `convolve`, `patch_dist`,
`img_width`, `img_height`, `worley_id`, `select`, `rec709_to_linear`, `linear_to_rec709`,
`acescg_to_linear`, `linear_to_acescg`, `apply_lut3d` — can't be redefined as a user function
either; the type checker rejects it. This only matters if you try to write your own function
with one of those exact names — see the [Function Reference](Function-Reference) for the
current list of built-ins.

---

## Types overview

| Type | Description |
|------|-------------|
| `float` | Scalar floating-point — per-pixel tensor |
| `int` | Integer — per-pixel tensor (stored as float internally) |
| `vec2` | 2-component vector (XY) — the type of `curl()`, `sample_grad()`, and manual UV math |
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

### Uniform vs. per-pixel conditions

Whether a condition can differ from pixel to pixel changes what `break`/`continue`/`return` and
a loop bound actually do.

**Uniform** means one value for the whole cook: literals, scalar/string `$params`, the built-ins
listed above, and math over those. A uniform `if` runs only the branch it takes.

**Per-pixel** means anything that reads an `@` input, `u`/`v`/`ix`/`iy`/`fi`, or a value derived
from one (including a reduction like `img_min(@A)`, which is one value per frame but still
counts as per-pixel here). A per-pixel `if` runs **both** branches on every pixel and blends the
result — see [Sampling, Noise, and Color](Sampling-Noise-and-Color) for why nothing is "skipped"
there.

What changes is `break`, `continue`, `return`, and a per-pixel loop bound *inside* a per-pixel
`if`. Without a pragma (the default, and every program written before language `0.25`), one of
those statements firing for **any** pixel fires it for **every** pixel — the classic gotcha where
`if (found) { break; }` stops the whole loop the instant the *first* pixel matches, not just that
one:

```c
// Default (0.23/0.24) rules: this breaks for EVERY pixel the moment
// ANY pixel's condition is true — not just that pixel.
float found = -1.0;
for (int i = 0; i < 8; i++) {
    if (fetch(@A, ix + i, iy).r > 0.9) {
        found = float(i);
        break;          // fires for every pixel, not just this one
    }
}
```

To scope it per-pixel under those rules, keep a flag instead of breaking:

```c
float found = -1.0;
float hit = 0.0;
for (int i = 0; i < 8; i++) {
    if (hit < 0.5 && fetch(@A, ix + i, iy).r > 0.9) {
        found = float(i);
        hit = 1.0;
    }
}
```

### Masked per-pixel control flow (`//!tex 0.25`)

Since language version `0.25`, a pragma comment on the program's own first line gives
`break`/`continue`/`return` their per-pixel meaning directly — no flag variable needed:

```c
//!tex 0.25
float found = -1.0;
for (int i = 0; i < 8; i++) {
    if (fetch(@A, ix + i, iy).r > 0.9) {
        found = float(i);
        break;          // now clears only THIS pixel's mask for the rest of the loop
    }
}
@OUT = vec3(found / 8.0);
```

Under the pragma, each active region (a loop, one pass of a loop, a function call) tracks a
per-pixel **live** mask: `break` clears a pixel's bit for the rest of the loop, `continue` clears
it for the rest of the current pass only, and `return` records a pixel's value and retires it
from the rest of the function — a pixel that already left keeps the value it left with, while the
rest of the block keeps running for pixels still live. The loop still runs for as many passes as
the neediest pixel (so it splits into strips/windows exactly as before), but each pixel's own
*value* stops changing once its own condition goes false.

The pragma is a request, not a promise. If a saved program asks for a language version newer than
the running TEX build implements, it silently falls back to the pre-`0.25` rules (with an
advisory, `W7004`, if you ask for it via `tex_api.check()`). A program with no pragma always keeps
computing exactly what it computed before `0.25` shipped — this is opt-in, not a change to
existing code.

Two things never get per-pixel semantics, pragma or not, because a string has no per-pixel form:
a **string** chosen per pixel (assigned inside a per-pixel `if`, or picked by a per-pixel `?:`)
and a per-pixel value cast straight to a string. Both fall back to a whole-region vote/mean, same
as before `0.25` — see [Working with Strings](Working-with-Strings).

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
| `px` | float | One pixel's width as a fraction of the frame (`1/iw`) |
| `py` | float | One pixel's height as a fraction of the frame (`1/ih`) |
| `fi` | float | Frame/batch index, 0 → B-1 (per-pixel — each pixel knows its frame) |
| `fn` | float | Total frames/batch count (scalar) |
| `ic` | float | Latent channel count (4 for SD1.5/SDXL, 16 for SD3, 0 for non-latent) |
| `frame` | float | The host playhead's frame number. Reads `0` under ComfyUI (no playhead) |
| `fps` | float | The host's frame rate. Reads `0` under ComfyUI |
| `time` | float | The host's playhead time in seconds. Reads `0` under ComfyUI |
| `PI` | float | 3.14159… |
| `TAU` | float | 6.28318… (2·PI) |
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
- [Function Reference](Function-Reference) — all 157 built-in functions
