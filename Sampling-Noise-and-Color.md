# Sampling, Noise, and Color

This page covers the functions most useful for texture manipulation: pixel sampling, procedural noise, and color space conversion.

---

## Sampling functions

All sampling functions return `vec4`. Coordinates out of bounds are clamped to the image edge — no black borders, no errors.

### `fetch(@image, px, py)` — nearest neighbor, pixel coords

```c
vec4 center = fetch(@image, ix, iy);         // current pixel
vec4 right  = fetch(@image, ix + 1, iy);     // one pixel right
vec4 above  = fetch(@image, ix, iy - 1);     // one pixel up
```

Use `ix` and `iy` as the current pixel cursor. Best for discrete neighbor patterns: convolutions, blurs, edge detection.

### `sample(@image, u, v)` — bilinear, UV coords

```c
vec4 shifted = sample(@image, u + 0.01, v);       // shift right 1%
vec4 flipped = sample(@image, 1.0 - u, v);        // horizontal flip
vec4 zoomed  = sample(@image, u * 0.5 + 0.25, v * 0.5 + 0.25);  // zoom to center
```

Use normalized UV coordinates (0→1). Bilinear interpolation gives smooth results for sub-pixel offsets.

### `sample_cubic(@image, u, v)` — Catmull-Rom bicubic

Smoother than bilinear — better for distortions, warps, and effects where continuity matters. Slightly more expensive than bilinear.

```c
@OUT = sample_cubic(@image, su, sv);    // good for swirl distortion
```

### `sample_lanczos(@image, u, v)` — Lanczos-3

Sharpest reconstruction with minimal ringing. Best for resampling and upscaling. Most expensive of the three.

```c
@OUT = sample_lanczos(@image, u * 0.5, v);    // stretch left half
```

### Comparison

| Function | Quality | Speed | Best for |
|----------|---------|-------|---------|
| `fetch` | Blocky | Fastest | Convolutions, discrete neighbor ops |
| `sample` | Smooth (bilinear) | Fast | General warps and sampling |
| `sample_cubic` | Smoother (bicubic) | Medium | Distortions, morphs |
| `sample_lanczos` | Sharpest | Slowest | Resampling, upscaling |

---

## Blur and filtering functions

Unlike `fetch`/`sample`, these read a *neighborhood* rather than a single point — TEX knows how
far each one reaches and tiles them correctly under memory pressure (see [Interactive
Cooking](Interactive-Cooking)).

| Function | Description |
|----------|-------------|
| `gauss_blur(@A, sigma)` | Separable Gaussian blur. Kernel radius ≈ 3×sigma pixels. |
| `bilateral_filter(@A, sigma_s, sigma_r)` | Edge-preserving blur — smooths within regions, keeps edges. Window capped at 7×7. |
| `erode(@A, radius)` | Morphological erosion (local min) — shrinks bright regions/masks. |
| `dilate(@A, radius)` | Morphological dilation (local max) — grows bright regions/masks. |
| `convolve(@A, kernel[, normalize])` | General image-kernel convolution. `kernel` is a second IMAGE/MASK binding read whole (1–257 taps per axis); one plane broadcasts to every channel, or a matching channel count weights per channel. `normalize=1` (default) divides by the kernel sum. |
| `patch_dist(@A, dx, dy, radius)` | Mean squared difference between the patch at this pixel and the patch `(dx, dy)` pixels away — the core of a non-local-means denoiser. |

```c
f$sigma = 2.0;
@OUT = gauss_blur(@image, $sigma);

f$radius = 3.0;
@mask = erode(@mask, $radius);   // shrink a matte

// Blur one image using a second image as the convolution kernel
@OUT = convolve(@image, @kernel_image);
```

### Mipmap sampling

For a blur whose radius scrubs live, sampling a precomputed mip chain is far cheaper than
re-blurring every frame:

| Function | Description |
|----------|-------------|
| `sample_mip(@A, u, v, lod)` | Mipmap sample with LOD. `lod=0` is full res, `1` is half, trilinear between levels. |
| `sample_mip_gauss(@A, u, v, lod)` | Same, but the pyramid is Gaussian-prefiltered — smoother, closer to a true exponential blur. |

```c
f$lod = 2.0;
@OUT = sample_mip_gauss(@image, u, v, $lod);
```

---

## Cross-frame sampling

Read pixels from a different frame in the batch. Useful for temporal effects.

### `fetch_frame(@image, frame, px, py)` — nearest neighbor

```c
vec4 prev = fetch_frame(@frames, fi - 1, ix, iy);    // previous frame
vec4 curr = fetch_frame(@frames, fi, ix, iy);         // current frame
vec4 next = fetch_frame(@frames, fi + 1, ix, iy);     // next frame
```

Frame indices are clamped to `[0, B-1]` — reading past the last frame returns the last frame.

### `sample_frame(@image, frame, u, v)` — bilinear

```c
vec4 ref_frame = sample_frame(@frames, 0, u, v);    // always read frame 0
```

See [Batch and Temporal Processing](Batch-and-Temporal-Processing) for temporal effect recipes.

---

## Noise functions

All noise functions return `float`. Scale `u` and `v` by a frequency multiplier to control detail level.

### `perlin(x, y)` — 2D Perlin noise

Classic gradient noise. Deterministic, C² continuous (smooth). Returns float in `[-1, 1]`.

```c
float n = perlin(u * 8.0, v * 8.0);    // 8× frequency
float remapped = n * 0.5 + 0.5;        // remap to [0, 1]
```

### `simplex(x, y)` — 2D Simplex noise

Similar to Perlin but with fewer directional grid artifacts. Returns float in `[-1, 1]`.

```c
float n = simplex(u * 6.0, v * 6.0);
```

### `fbm(x, y, octaves)` — Fractional Brownian Motion

Multi-octave Perlin noise. Each octave adds finer detail. `octaves` must be 1–10.

```c
float n = fbm(u * 4.0, v * 4.0, 6);    // 6 octaves of detail
```

Higher octaves = more detail = more compute. For most effects, 4–6 octaves is a good range.

### The rest of the noise family

Beyond `perlin`/`simplex`/`fbm`, TEX ships several noise variants tuned for different looks —
all `float`-returning unless noted, all frequency-scaled the same way (`fn(u * freq, v * freq)`):

| Function | Description |
|----------|-------------|
| `billow(x, y, octaves)` | `abs(fbm)` — puffy, cloud-like shapes instead of smooth rolling ones |
| `turbulence(x, y, octaves)` | Sum of `abs(noise)` per octave — veiny/marbled patterns |
| `ridged(x, y, octaves)` | Ridged multifractal — sharp ridges, good for mountains/terrain |
| `flow(x, y, angle)` | Perlin rotated by `angle` per octave — avoids the static look of plain fbm |
| `curl(x, y)` | Curl of a 2D noise field — returns `vec2`, always divergence-free (good for flow-like distortion) |
| `worley_f1(x, y)` | Worley/cellular noise — distance to the nearest cell center |
| `worley_f2(x, y)` | Distance to the *second*-nearest cell center |
| `voronoi(x, y)` | Alias of `worley_f1` |
| `worley_id(x, y)` | A stable per-cell id in `[0, 1]` — use this (not `worley_f1`'s distance) when you want one color per cell |
| `alligator(x, y)` | Cellular crack patterns |

```c
// Voronoi cells, one flat color per cell
float id = worley_id(u * 10.0, v * 10.0);
@OUT = vec3(fract(id * 17.0), fract(id * 29.0), fract(id * 53.0));

// Curl-noise distortion
vec2 c = curl(u * 4.0, v * 4.0);
@OUT = sample(@image, u + c.x * 0.02, v + c.y * 0.02);
```

### Procedural cloud example

```c
f$frequency = 6.0;

vec4 _ref = @ref;                            // set resolution
float n = fbm(u * $frequency, v * $frequency, 6);
float cloud = smoothstep(0.3, 0.7, n * 0.5 + 0.5);

vec3 sky   = vec3(0.4, 0.6, 0.9);
vec3 white = vec3(1.0, 1.0, 1.0);
@OUT = lerp(sky, white, cloud);
```

### Procedural terrain example

```c
f$frequency = 4.0;

vec4 _ref = @ref;
float height = simplex(u * $frequency, v * $frequency) * 0.5 + 0.5;
height += simplex(u * $frequency * 2.0, v * $frequency * 2.0) * 0.25;
height = clamp(height, 0.0, 1.0);

vec3 water = vec3(0.1, 0.3, 0.7);
vec3 grass = vec3(0.2, 0.6, 0.15);
vec3 rock  = vec3(0.5, 0.45, 0.4);
vec3 snow  = vec3(0.95, 0.95, 1.0);

vec3 color = water;
if (height > 0.35) { color = lerp(water, grass, smoothstep(0.35, 0.45, height)); }
if (height > 0.55) { color = lerp(grass, rock,  smoothstep(0.55, 0.70, height)); }
if (height > 0.80) { color = lerp(rock,  snow,  smoothstep(0.80, 0.90, height)); }

@terrain  = vec4(color, 1.0);
@heightmap = height;
```

---

## Color functions

### `luma(x)` — perceptual luminance

```c
float brightness = luma(@image);    // works on vec3 or vec4
```

Formula: `0.2126·R + 0.7152·G + 0.0722·B`. Returns `float`.

### `rgb2hsv(v)` — RGB to HSV

```c
vec3 hsv = rgb2hsv(@image.rgb);
float hue = hsv.r;          // hue [0, 1]
float sat = hsv.g;          // saturation [0, 1]
float val = hsv.b;          // value (brightness) [0, 1]
```

Input is vec3 (drop alpha first if working with vec4).

### `hsv2rgb(v)` — HSV to RGB

```c
vec3 shifted = vec3(fract(hsv.r + 0.1), hsv.g, hsv.b);
@OUT = hsv2rgb(shifted);
```

### Hue shift recipe

```c
f$shift = 0.0;   // 0.0 → 1.0, wraps around

vec3 hsv = rgb2hsv(@image.rgb);
hsv.r = fract(hsv.r + $shift);
@OUT = hsv2rgb(hsv);
```

### Saturation boost

```c
f$boost = 1.5;

vec3 hsv = rgb2hsv(@image.rgb);
hsv.g = clamp(hsv.g * $boost, 0.0, 1.0);
@OUT = hsv2rgb(hsv);
```

---

## Linear-light color conversions

Blurring, blending, and lighting math done on gamma-encoded pixels (ordinary sRGB image data)
produces subtly wrong results — dark halos around bright edges, blends that look muddier or
brighter than they should. The fix is to convert to a **linear-light** representation first,
do the math there, then convert back:

| Function | Description |
|----------|-------------|
| `srgb_to_linear(c)` | Gamma-encoded sRGB → linear light |
| `linear_to_srgb(c)` | Linear light → gamma-encoded sRGB (inverse) |
| `rec709_to_linear(c)` | Gamma-encoded Rec.709 → linear light — a distinct curve from sRGB, matters for broadcast/video sources |
| `linear_to_rec709(c)` | Linear light → gamma-encoded Rec.709 (inverse) |
| `oklab_from_rgb(c)` | Linear RGB → OKLab — a perceptually-even space, good for mixing/interpolating hues without the muddy midpoints RGB lerp gives you |
| `oklab_to_rgb(lab)` | OKLab → linear RGB (inverse) |
| `acescg_to_linear(c)` | ACEScg (AP1 primaries) → linear Rec.709/sRGB, via a fixed 3×3 matrix |
| `linear_to_acescg(c)` | Linear Rec.709/sRGB → ACEScg (inverse) |
| `apply_lut3d(rgb, lut)` | Trilinear 3D LUT lookup. `lut` is a second binding holding an `[N,N,N,3]` tensor (load a `.cube` file on the host side and wire it in) |

```c
// Blur that respects linear light — no dark-halo fringing on hard edges
vec3 lin = srgb_to_linear(@image.rgb);
vec3 blurred = gauss_blur(vec4(lin, 1.0), 4.0).rgb;   // blur in linear space
@OUT = linear_to_srgb(blurred);

// Perceptually-even hue mix (OKLab) instead of a muddy RGB lerp
vec3 a = oklab_from_rgb(@base.rgb);
vec3 b = oklab_from_rgb(@overlay.rgb);
@OUT = oklab_to_rgb(lerp(a, b, 0.5));
```

`apply_lut3d` needs a LUT loaded and wired as an ordinary image-shaped binding — see
`examples/` for a worked `.cube`-driven grade.

---

## Compositing and blend modes

Standard Porter-Duff compositing and the familiar blend-mode family, all working directly on
`vec3`/`vec4`:

| Function | Description |
|----------|-------------|
| `premultiply(rgba)` | Straight → premultiplied alpha (`rgb *= a`) |
| `unpremultiply(rgba)` | Premultiplied → straight alpha (`rgb /= a`) |
| `over(fg, bg)` | Porter-Duff "over" — composite `fg` atop `bg` (straight-alpha RGBA) |
| `under(fg, bg)` | `fg` composited under `bg` (`= over(bg, fg)`) |
| `atop(fg, bg)` | "atop" — `fg` confined to `bg`'s coverage |
| `screen(a, b)` | `1 - (1-a)(1-b)` — brightens |
| `overlay(a, b)` | Multiply/screen depending on the base value |
| `hard_light(a, b)` | Overlay with the operands swapped |
| `soft_light(a, b)` | Pegtop soft-light — gentler than hard-light |
| `color_dodge(a, b)` | Brightens the base by the blend value |
| `color_burn(a, b)` | Darkens the base by the blend value |
| `linear_light(a, b)` | `clamp(a + 2b - 1)` |
| `vivid_light(a, b)` | Burn/dodge combined, split at 0.5 |

```c
// Composite a straight-alpha foreground over a background
@OUT = over(@fg, @bg);

// Screen blend
@OUT = screen(@base.rgb, @overlay.rgb);
```

---

## Image reduction functions

Compute statistics across the entire image. Results are broadcast-friendly tensors that you can use directly in per-pixel expressions.

| Function | Returns | Description |
|----------|---------|-------------|
| `img_mean(@A)` | same type as @A | Mean of all pixels per channel |
| `img_min(@A)` | same type as @A | Minimum per channel |
| `img_max(@A)` | same type as @A | Maximum per channel |
| `img_sum(@A)` | same type as @A | Sum of all pixels per channel |
| `img_median(@A)` | same type as @A | Median per channel |
| `img_width(@A)` | float | Width in pixels of *this specific binding* — not the cook grid |
| `img_height(@A)` | float | Height in pixels of *this specific binding* — not the cook grid |

Each frame in a batch is reduced independently. Results broadcast naturally via PyTorch.

`img_width`/`img_height` answer a different question than the built-in `iw`/`ih`: `iw`/`ih` are
the *cook grid* (the broadcast consensus across every binding the program reads), while
`img_width(@A)`/`img_height(@A)` report the extent of one particular binding — useful when a
second input (a convolution kernel, a mask at another resolution) doesn't share the main
image's size.

### Auto-levels

```c
vec4 lo = img_min(@image);
vec4 hi = img_max(@image);
@OUT = (@image - lo) / max(hi - lo, 0.001);
```

### Threshold above average

```c
float avg = luma(img_mean(@image));
@OUT = step(avg, luma(@image));
```

### Normalize mask to [0, 1]

```c
float lo = img_min(@mask);
float hi = img_max(@mask);
@OUT = (@mask - lo) / max(hi - lo, 0.001);
```

---

## Related pages

- [Working with Images](Working-with-Images) — practical image recipes
- [Batch and Temporal Processing](Batch-and-Temporal-Processing) — cross-frame sampling
- [Function Reference](Function-Reference) — complete function signatures
