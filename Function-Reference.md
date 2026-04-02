# Function Reference

Complete reference for all 123 built-in TEX functions, grouped by category. Each entry shows the signature, return type, and a brief description.

**Return type notation:** `-> T` means the function always returns type T. `-> same` means the return type matches the first argument's type. `-> promoted` means the return type is the promoted type across all arguments.

---

## Math

These functions work element-wise on any numeric type (float, int, vec3, vec4).

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `sin(x)` | float/vec | -> same | Sine (radians) |
| `cos(x)` | float/vec | -> same | Cosine (radians) |
| `tan(x)` | float/vec | -> same | Tangent (radians) |
| `asin(x)` | float/vec | -> same | Arcsine (radians). NaN for \|x\| > 1 |
| `acos(x)` | float/vec | -> same | Arccosine (radians). NaN for \|x\| > 1 |
| `atan(x)` | float/vec | -> same | Arctangent (radians), 1-arg form |
| `atan2(y, x)` | float, float | -> same | Arctangent of y/x with quadrant |
| `sinh(x)` | float/vec | -> same | Hyperbolic sine |
| `cosh(x)` | float/vec | -> same | Hyperbolic cosine |
| `tanh(x)` | float/vec | -> same | Hyperbolic tangent |
| `sincos(x)` | float | -> vec2 | Returns vec2(sin(x), cos(x))  --  both in one call |
| `sqrt(x)` | float/vec | -> same | Square root. NaN for x < 0 |
| `pow(x, y)` | float/vec, float/vec | -> same | x raised to the power y |
| `pow2(x)` | float/vec | -> same | 2^x (two to the power x) |
| `pow10(x)` | float/vec | -> same | 10^x (ten to the power x) |
| `exp(x)` | float/vec | -> same | e^x |
| `log(x)` | float/vec | -> same | Natural logarithm. −Inf for x = 0 |
| `log2(x)` | float/vec | -> same | Base-2 logarithm |
| `log10(x)` | float/vec | -> same | Base-10 logarithm |
| `abs(x)` | float/vec | -> same | Absolute value |
| `sign(x)` | float/vec | -> same | −1.0, 0.0, or +1.0 |
| `floor(x)` | float/vec | -> same | Round toward −∞ |
| `ceil(x)` | float/vec | -> same | Round toward +∞ |
| `round(x)` | float/vec | -> same | Round to nearest integer |
| `trunc(x)` | float/vec | -> same | Truncate toward zero: `trunc(-2.7)` -> `-2.0` |
| `fract(x)` | float/vec | -> same | Fractional part: x − floor(x) |
| `mod(x, y)` | float/vec, float/vec | -> same | x modulo y (same as `x % y`) |
| `hypot(x, y)` | float, float | -> same | sqrt(x² + y²), numerically stable |
| `degrees(x)` | float/vec | -> same | Radians to degrees |
| `radians(x)` | float/vec | -> same | Degrees to radians |
| `isnan(x)` | float/vec | -> float | 1.0 if x is NaN, else 0.0 |
| `isinf(x)` | float/vec | -> float | 1.0 if x is ±Inf, else 0.0 |
| `spow(x, y)` | float/vec, float/vec | -> same | Sign-safe power: sign(x) * \|x\|^y  --  avoids NaN on negative bases |
| `sdiv(a, b)` | float/vec, float/vec | -> same | Safe division: a/b, returns 0 when b ≈ 0 |

**Edge cases to know:**
- `sqrt(-1)` -> NaN
- `log(0)` -> −Inf
- `asin(2)` -> NaN
- `pow(0, -1)` -> Inf
- `mod(x, 0)` -> NaN

---

## Interpolation and clamping

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `min(a, b)` | any, any | -> promoted | Minimum of two values, element-wise |
| `max(a, b)` | any, any | -> promoted | Maximum of two values, element-wise |
| `clamp(x, lo, hi)` | any, any, any | -> same | Clamp x to [lo, hi] |
| `lerp(a, b, t)` | any, any, float | -> promoted | Linear interpolate: a + t*(b−a) |
| `mix(a, b, t)` | any, any, float | -> promoted | Alias for `lerp`  --  identical behavior |
| `fit(v, oMin, oMax, nMin, nMax)` | 5 floats | -> same | Remap v from [oMin, oMax] to [nMin, nMax] |
| `smoothstep(lo, hi, x)` | float, float, float | -> same | Smooth S-curve: 0 below lo, 1 above hi |
| `step(edge, x)` | float, float | -> same | 0.0 if x < edge, else 1.0 (hard threshold) |

**`fit` example:**
```c
// Remap pixel brightness from [0.2, 0.8] range to [0, 1]
float remapped = fit(luma(@image), 0.2, 0.8, 0.0, 1.0);
```

**`smoothstep` example:**
```c
float edge = smoothstep(0.3, 0.7, dist);  // smooth transition between 0.3 and 0.7
```

---

## Vector operations

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `dot(a, b)` | vec, vec | -> float | Dot product (scalar) |
| `length(v)` | vec | -> float | Vector magnitude (scalar) |
| `distance(a, b)` | vec, vec | -> float | Euclidean distance between two points |
| `normalize(v)` | vec | -> same | Unit vector in direction of v |
| `cross(a, b)` | vec3, vec3 | -> vec3 | Cross product (3D only) |
| `reflect(i, n)` | vec, vec | -> same | Reflect incident vector i around normal n |

```c
float dist    = distance(point, vec3(0.5, 0.5, 0.0));
vec3  dir     = normalize(vec3(u - 0.5, v - 0.5, 0.0));
float facing  = dot(dir, normal);
vec3  mirror  = reflect(incident, surface_normal);
```

---

## Matrix operations

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `transpose(m)` | mat3/mat4 | -> same | Transpose matrix |
| `determinant(m)` | mat3/mat4 | -> float | Scalar determinant |
| `inverse(m)` | mat3/mat4 | -> same | Matrix inverse |

See [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices) for matrix usage examples.

---

## Color

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `luma(v)` | vec3/vec4 | -> float | Perceptual luminance: 0.2126R + 0.7152G + 0.0722B |
| `rgb2hsv(v)` | vec3 | -> vec3 | Convert RGB to HSV. Result: H in [0,1], S in [0,1], V in [0,1] |
| `hsv2rgb(v)` | vec3 | -> vec3 | Convert HSV back to RGB |

```c
// Hue shift
vec3 hsv = rgb2hsv(@image.rgb);
hsv.r = fract(hsv.r + 0.1);    // shift hue by 0.1
@OUT = hsv2rgb(hsv);
```

---

## Spatial sampling

All sampling functions return the same type as the input image. Out-of-bounds coordinates clamp to the image edge.

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `fetch(@A, px, py)` | binding, int, int | -> same | Nearest-neighbor at pixel coordinates |
| `sample(@A, u, v)` | binding, float, float | -> same | Bilinear at UV [0, 1] |
| `sample_cubic(@A, u, v)` | binding, float, float | -> same | Catmull-Rom bicubic at UV [0, 1] |
| `sample_lanczos(@A, u, v)` | binding, float, float | -> same | Lanczos-3 at UV [0, 1] |
| `sample_mip(@A, u, v, lod)` | binding, float, float, float | -> same | Mipmap sampling with LOD. 0 = full res, 1 = half, etc. Trilinear between levels |
| `sample_mip_gauss(@A, u, v, lod)` | binding, float, float, float | -> same | Gaussian-prefiltered mipmap. Smoother pyramid than `sample_mip` |
| `gauss_blur(@A, sigma)` | binding, float | -> same | Separable Gaussian blur. Kernel radius = 3x sigma pixels |
| `bilateral_filter(@A, sigma_s, sigma_r)` | binding, float, float | -> same | Edge-preserving bilateral filter. sigma_s = spatial, sigma_r = range (color similarity). Best for small kernels |
| `sample_grad(@A, u, v)` | binding, float, float | -> vec2 | Luminance gradient via central differences. Returns vec2(dx, dy) |

---

## Temporal sampling

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `fetch_frame(@A, frame, px, py)` | binding, int, int, int | -> same | Nearest-neighbor from a specific frame |
| `sample_frame(@A, frame, u, v)` | binding, int, float, float | -> same | Bilinear from a specific frame |

Frame indices clamp to `[0, B-1]`. Safe to use on single-frame images.

---

## Noise

All noise functions accept an optional `z` parameter for 3D evaluation: `perlin(x, y, z)`, `fbm(x, y, z, octaves)`, etc. 2D calls remain backward compatible.

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `perlin(x, y [,z])` | float, float [,float] | -> float | Perlin gradient noise, range [−1, 1] |
| `simplex(x, y [,z])` | float, float [,float] | -> float | Simplex noise, range [−1, 1], fewer artifacts |
| `fbm(x, y [,z], octaves)` | float, float [,float], int | -> float | Fractional Brownian Motion (multi-octave Perlin), octaves 1 - 10 |
| `worley_f1(x, y [,z])` | float, float [,float] | -> float | Worley (cell) noise  --  distance to nearest cell center |
| `worley_f2(x, y [,z])` | float, float [,float] | -> float | Worley noise  --  distance to second-nearest cell center |
| `voronoi(x, y [,z])` | float, float [,float] | -> float | Voronoi cell ID noise |
| `curl(x, y [,z])` | float, float [,float] | -> vec2/vec3 | Divergence-free flow field. Returns vec2 in 2D, vec3 in 3D |
| `ridged(x, y [,z], octaves)` | float, float [,float], int | -> float | Ridged FBM variant  --  sharp ridges |
| `billow(x, y [,z], octaves)` | float, float [,float], int | -> float | Billow FBM variant  --  cloud-like soft billows |
| `turbulence(x, y [,z], octaves)` | float, float [,float], int | -> float | Turbulence FBM variant  --  absolute-value Perlin |
| `flow(x, y [,z], octaves)` | float, float [,float], int | -> float | Flow noise  --  time-varying domain-warped Perlin |
| `alligator(x, y [,z])` | float, float [,float] | -> float | Alligator noise  --  layered cell noise with ridge accumulation |

Scale inputs by frequency: `perlin(u * 8.0, v * 8.0)` gives 8× detail.
Remap output to [0, 1]: `n * 0.5 + 0.5`.

---

## SDF primitives

Signed distance field functions return the signed distance from a point to a shape (negative inside, positive outside).

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `sdf_circle(px, py, radius)` | float, float, float | -> float | Distance to circle centered at origin |
| `sdf_box(px, py, half_w, half_h)` | float, float, float, float | -> float | Distance to axis-aligned box centered at origin |
| `sdf_line(px, py, ax, ay, bx, by)` | 6 floats | -> float | Distance to line segment from (ax,ay) to (bx,by) |
| `sdf_polygon(px, py, radius, sides)` | float, float, float, int | -> float | Distance to regular polygon (sides ≥ 3) |

Combine SDFs using standard math: `min(a, b)` for union, `max(a, b)` for intersection, `max(a, -b)` for subtraction. Use `smin`/`smax` for smooth blending.

---

## Smooth blending

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `smin(a, b, k)` | float, float, float | -> float | Polynomial smooth minimum with radius k |
| `smax(a, b, k)` | float, float, float | -> float | Polynomial smooth maximum with radius k |

Useful for organic blending of SDF shapes. Larger `k` values produce a wider blend region.

---

## Image reductions

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `img_mean(@A)` | binding | -> same type | Mean of all pixels, per channel, per frame |
| `img_min(@A)` | binding | -> same type | Minimum per channel per frame |
| `img_max(@A)` | binding | -> same type | Maximum per channel per frame |
| `img_sum(@A)` | binding | -> same type | Sum of all pixels per channel per frame |
| `img_median(@A)` | binding | -> same type | Median per channel per frame |

Results broadcast back to full `[B, H, W, C]` for use in per-pixel expressions.

---

## String functions

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `str(x)` | number | -> string | Convert number to string |
| `len(s)` | string | -> float | Character count |
| `replace(s, old, new)` | string, string, string | -> string | Replace all occurrences |
| `strip(s)` | string | -> string | Trim leading/trailing whitespace |
| `lower(s)` | string | -> string | Convert to lowercase |
| `upper(s)` | string | -> string | Convert to uppercase |
| `contains(s, sub)` | string, string | -> float | 1.0 if sub found, else 0.0 |
| `startswith(s, prefix)` | string, string | -> float | 1.0 if prefix matches |
| `endswith(s, suffix)` | string, string | -> float | 1.0 if suffix matches |
| `find(s, sub)` | string, string | -> float | Index of sub, or −1.0 |
| `substr(s, start)` | string, number | -> string | Substring from start (0-indexed) |
| `substr(s, start, len)` | string, number, number | -> string | Substring with length limit |
| `to_int(s)` | string | -> int | Parse integer |
| `to_float(s)` | string | -> float | Parse float |
| `sanitize_filename(s)` | string | -> string | Remove illegal filename characters |
| `split(s, sep)` | string, string | -> string array | Split string by separator |
| `lstrip(s)` | string | -> string | Remove leading whitespace |
| `rstrip(s)` | string | -> string | Remove trailing whitespace |
| `pad_left(s, len, char)` | string, int, string | -> string | Pad string on the left to given length |
| `pad_right(s, len, char)` | string, int, string | -> string | Pad string on the right to given length |
| `format(fmt, ...)` | string, ... | -> string | Format string with positional arguments |
| `repeat(s, n)` | string, int | -> string | Repeat string n times |
| `str_reverse(s)` | string | -> string | Reverse a string |
| `count(s, sub)` | string, string | -> float | Count occurrences of sub in s |
| `matches(s, pattern)` | string, string | -> float | 1.0 if regex pattern matches, else 0.0 |
| `char_at(s, index)` | string, int | -> string | Character at index (0-based) |
| `hash(s)` | string | -> string | SHA-256 hash of string |
| `hash_float(s)` | string | -> float | Numeric hash of string (0.0 - 1.0) |
| `hash_int(s)` | string | -> int | Integer hash of string |

---

## Array functions

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `sort(arr)` | array | -> same array type | Ascending sort (per-channel for vec, alphabetical for strings) |
| `reverse(arr)` | array | -> same array type | Reverse element order |
| `arr_sum(arr)` | array | -> element type | Sum of all elements |
| `arr_min(arr)` | array | -> element type | Minimum element |
| `arr_max(arr)` | array | -> element type | Maximum element |
| `arr_avg(arr)` | array | -> element type | Mean of elements |
| `median(arr)` | array | -> element type | Median element (or per-channel median for vec arrays) |
| `len(arr)` | array | -> float | Number of elements |
| `join(arr, sep)` | string array, string | -> string | Concatenate with separator |

Note: `len()` works on both strings and arrays  --  the argument type determines behavior.

---

## Quick find: functions by task

**Blur / filter:** `fetch`, `gauss_blur`, `bilateral_filter`, `sample_mip`, `sample_mip_gauss`, `sort`, `median`
**Noise / procedural:** `perlin`, `simplex`, `fbm`, `worley_f1`, `worley_f2`, `voronoi`, `curl`, `ridged`, `billow`, `turbulence`, `flow`, `alligator`
**SDF / shapes:** `sdf_circle`, `sdf_box`, `sdf_line`, `sdf_polygon`, `smin`, `smax`
**Color grading:** `luma`, `rgb2hsv`, `hsv2rgb`, `lerp`, `clamp`, `fit`, `smoothstep`
**Sampling / warp:** `sample`, `sample_cubic`, `sample_lanczos`, `sample_mip`, `sample_grad`
**Temporal:** `fetch_frame`, `sample_frame`
**Image stats:** `img_mean`, `img_min`, `img_max`, `img_sum`, `img_median`
**String handling:** `str`, `replace`, `lower`, `upper`, `strip`, `split`, `join`, `format`, `sanitize_filename`, `matches`
**Array operations:** `sort`, `reverse`, `arr_sum`, `arr_min`, `arr_max`, `arr_avg`, `median`
**Safe math:** `spow`, `sdiv`, `isnan`, `isinf`, `clamp`, `max`
