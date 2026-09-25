# TEX Wrangle — LLM authoring cheatsheet

> Paste this whole page into an LLM to have it write TEX programs. **Generated** (`tools/gen_llm_cheatsheet.py`) from the registry — do not edit by hand.

## What TEX is

A GLSL-like per-pixel expression language for ComfyUI. You write one program; it runs once per pixel over image tensors `[B,H,W,C]`. No `main()`, no explicit loop over pixels — the per-pixel loop is implicit. Statements end with `;`.

## Bindings (how data gets in and out)

- **Inputs:** `@A`, `@B`, … `@H` — the wired IMAGE/MASK/LATENT sockets. `@A.rgb` is a `vec3`, `@A.r` a `float`, `@A` a `vec4` (a MASK reads as a scalar).
- **Output:** assign `@OUT` (an IMAGE wants a `vec3`/`vec4`; the result is clamped to `[0,1]` and the 3-channel RGB is what leaves the node). Extra outputs: `@name = expr`.
- **Parameters:** `$name` creates a float widget on the node (e.g. `$contrast`). Great for anything a user should tweak without editing code.

## Built-in variables

- `ix`, `iy` — integer pixel coordinates. `iw`, `ih` — image width/height (floats).
- `u`, `v` — normalized coordinates in `[0,1]` (`u` = x/width, `v` = y/height).
- `PI`, `E` — the constants.
- **⚠ `v` is reserved** (the normalized y-coordinate). This is the #1 pitfall: do NOT name a variable `v` — it silently shadows the built-in. Same care for `u`/`ix`/`iy`.

## Types & operators

- Scalars `float`/`int`; vectors `vec2`/`vec3`/`vec4`; matrices `mat3`/`mat4`; also `string` and arrays. Swizzle like GLSL: `.xyz`, `.rgb`, `.bgr`, `.xy`, `.wzyx`.
- Arithmetic `+ - * /`, comparisons, `&&`/`||`/`!`. Vectors operate component-wise; `vec3 * float` broadcasts. `mat3 * vec3` is a transform.
- Control flow: `if (cond) { … } else { … }` (vectorized per-pixel), `for`/`while` with `break`/`continue`. Loop bounds should be compile-time-bounded for speed.

## Pitfalls (the failure classes)

1. **`v` (and `u`/`ix`/`iy`) are reserved built-ins** — never use them as variable names.
2. **IMAGE output is clamped to `[0,1]` and RGB-only** — return `vec3`/`vec4`; alpha and out-of-range values are dropped/clamped.
3. **Divide safely:** raw `/` by a possibly-zero value gives `NaN` (paints magenta with `debug_nan_highlight`). Use `sdiv(a, b)` (returns 0 when `b≈0`) when the denominator can vanish.
4. **Spatial reads use `sample(@A, u, v)`** — indexing another pixel means sampling by normalized coordinate, not array indexing. Offsets are in `1/iw`, `1/ih` units.
5. **`precision="auto"` is accuracy-safe, not a speedup** — leave `precision=fp32` unless you know you want the fp16 path.

## Function signatures (157 stdlib functions)

- **Math:** `sin(x) → float`  ·  `cos(x) → float`  ·  `tan(x) → float`  ·  `asin(x) → float`  ·  `acos(x) → float`  ·  `atan(x) → float`  ·  `atan2(y, x) → float`  ·  `sincos(x) → vec2`  ·  `sinh(x) → float`  ·  `cosh(x) → float`  ·  `tanh(x) → float`  ·  `pow(x, y) → float`  ·  `sqrt(x) → float`  ·  `exp(x) → float`  ·  `log(x) → float`  ·  `log2(x) → float`  ·  `log10(x) → float`  ·  `abs(x) → float`  ·  `sign(x) → float`  ·  `pow2(x) → float`  ·  `pow10(x) → float`  ·  `hypot(x, y) → float`  ·  `floor(x) → float`  ·  `ceil(x) → float`  ·  `round(x) → float`  ·  `trunc(x) → float`  ·  `fract(x) → float`  ·  `mod(x, y) → float`  ·  `degrees(x) → float`  ·  `radians(x) → float`  ·  `spow(x, y) → float`  ·  `sdiv(a, b) → float`  ·  `isnan(x) → float`  ·  `isinf(x) → float`
- **Interpolation:** `min(a, b) → float`  ·  `max(a, b) → float`  ·  `clamp(x, lo, hi) → float`  ·  `lerp(a, b, t) → float`  ·  `mix(a, b, t) → float`  ·  `select(cond, a, b) → vec`  ·  `fit(x, inLo, inHi, outLo, outHi) → float`  ·  `step(edge, x) → float`  ·  `smoothstep(lo, hi, x) → float`
- **Vector:** `dot(a, b) → float`  ·  `length(v) → float`  ·  `distance(a, b) → float`  ·  `normalize(v) → vec`  ·  `cross(a, b) → vec3`  ·  `reflect(v, n) → vec`
- **Color:** `luma(rgb) → float`  ·  `hsv2rgb(hsv) → vec3`  ·  `rgb2hsv(rgb) → vec3`  ·  `srgb_to_linear(c) → vec`  ·  `linear_to_srgb(c) → vec`  ·  `oklab_from_rgb(c) → vec3`  ·  `oklab_to_rgb(lab) → vec3`  ·  `rec709_to_linear(c) → vec`  ·  `linear_to_rec709(c) → vec`  ·  `acescg_to_linear(c) → vec3`  ·  `linear_to_acescg(c) → vec3`  ·  `apply_lut3d(rgb, lut) → vec3`  ·  `premultiply(rgba) → vec4`  ·  `unpremultiply(rgba) → vec4`  ·  `over(fg, bg) → vec4`  ·  `under(fg, bg) → vec4`  ·  `atop(fg, bg) → vec4`  ·  `screen(a, b) → vec`  ·  `overlay(a, b) → vec`  ·  `hard_light(a, b) → vec`  ·  `soft_light(a, b) → vec`  ·  `color_dodge(a, b) → vec`  ·  `color_burn(a, b) → vec`  ·  `linear_light(a, b) → vec`  ·  `vivid_light(a, b) → vec`
- **Sampling:** `sample(img, u, v) → vec`  ·  `fetch(img, px, py) → vec`  ·  `sample_cubic(img, u, v) → vec`  ·  `sample_lanczos(img, u, v) → vec`  ·  `sample_mip(img, u, v, lod) → vec`  ·  `sample_mip_gauss(img, u, v, lod) → vec`  ·  `gauss_blur(img, sigma) → vec`  ·  `bilateral_filter(img, spatial_sigma, range_sigma) → vec`  ·  `convolve(img, kernel[, normalize]) → vec`  ·  `patch_dist(img, dx, dy, radius) → float`  ·  `erode(img, radius) → vec`  ·  `dilate(img, radius) → vec`  ·  `fetch_frame(img, frame, px, py) → vec`  ·  `sample_frame(img, frame, u, v) → vec`  ·  `sample_grad(img, u, v) → vec2`
- **Noise:** `perlin(x, y) → float`  ·  `simplex(x, y) → float`  ·  `fbm(x, y, octaves) → float`  ·  `worley_f1(x, y) → float`  ·  `worley_f2(x, y) → float`  ·  `voronoi(x, y) → float`  ·  `worley_id(x, y) → float`  ·  `billow(x, y, octaves) → float`  ·  `turbulence(x, y, octaves) → float`  ·  `ridged(x, y, octaves) → float`  ·  `flow(x, y, angle) → float`  ·  `curl(x, y) → vec2`  ·  `alligator(x, y) → float`
- **SDF & Smooth:** `sdf_circle(px, py, radius) → float`  ·  `sdf_box(px, py, half_w, half_h) → float`  ·  `sdf_line(x, y, x1, y1, x2, y2) → float`  ·  `sdf_polygon(px, py, radius, sides) → float`  ·  `smin(a, b, k) → float\|vec`  ·  `smax(a, b, k) → float\|vec`
- **Image Stats:** `img_min(img) → vec`  ·  `img_max(img) → vec`  ·  `img_mean(img) → vec`  ·  `img_sum(img) → vec`  ·  `img_median(img) → vec`  ·  `img_width(img) → float`  ·  `img_height(img) → float`
- **Strings:** `str(x) → string`  ·  `replace(s, old, new) → string`  ·  `strip(s) → string`  ·  `lower(s) → string`  ·  `upper(s) → string`  ·  `contains(s, sub) → float`  ·  `startswith(s, prefix) → float`  ·  `endswith(s, suffix) → float`  ·  `find(s, sub) → float`  ·  `substr(s, start, len?) → string`  ·  `len(x) → float`  ·  `repeat(s, n) → string`  ·  `str_reverse(s) → string`  ·  `matches(s, pattern) → float`  ·  `hash(s) → string`  ·  `hash_float(s) → float`  ·  `hash_int(s, max?) → int`  ·  `to_int(s) → int`  ·  `to_float(s) → float`  ·  `sanitize_filename(s) → string`  ·  `format(fmt, ...) → string`  ·  `split(s, sep) → string[]`  ·  `lstrip(s) → string`  ·  `rstrip(s) → string`  ·  `pad_left(s, width, fill) → string`  ·  `pad_right(s, width, fill) → string`  ·  `count(s, sub) → float`  ·  `char_at(s, idx) → string`
- **Arrays:** `sort(arr) → array`  ·  `reverse(arr) → array`  ·  `arr_sum(arr) → float`  ·  `arr_min(arr) → float`  ·  `arr_max(arr) → float`  ·  `median(arr) → float`  ·  `arr_avg(arr) → float`  ·  `join(arr, sep) → string`
- **Matrix:** `transpose(m) → mat`  ·  `determinant(m) → float`  ·  `inverse(m) → mat`
- **Batch / Temporal:** `fetch_frame(img, frame, px, py) → vec`  ·  `sample_frame(img, frame, u, v) → vec`  ·  `fetch_time(source, t, px, py) → vec`  ·  `sample_time(source, t, u, v) → vec`
- **Debugging:** `debug_print(label, value[, x, y]) → value`

## Worked examples (node intent → TEX)

Each of these compiles as-is.

**Brightness / contrast grade (a Color Grade node)**

```glsl
float b = $brightness;
float c = $contrast;
vec3 g = (@A.rgb - 0.5) * c + 0.5 + b;
@OUT = vec4(clamp(g, 0.0, 1.0), 1.0);
```

**Vignette (radial darkening toward the edges)**

```glsl
float d = distance(vec2(u, v), vec2(0.5, 0.5));
float falloff = smoothstep(0.8, 0.3, d);
@OUT = vec4(@A.rgb * falloff, 1.0);
```

**Channel swap + desaturate mix (a hue/mix node)**

```glsl
float y = luma(@A);
vec3 swapped = @A.bgr;
@OUT = vec4(mix(vec3(y), swapped, 0.5), 1.0);
```

**Horizontal box blur via neighbour sampling**

```glsl
vec3 acc = vec3(0.0);
for (int i = -2; i <= 2; i = i + 1) {
    acc = acc + sample(@A, u + float(i) / iw, v).rgb;
}
@OUT = vec4(acc / 5.0, 1.0);
```
