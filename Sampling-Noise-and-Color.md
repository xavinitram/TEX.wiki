# Sampling, Noise, and Color

This page covers the functions most useful for texture manipulation: pixel sampling, procedural noise, and color space conversion.

---

## Sampling functions

Sampling functions return the same type as their input image (typically `vec3` for standard ComfyUI images). Coordinates out of bounds are clamped to the image edge  --  no black borders, no errors.

### `fetch(@image, px, py)`  --  nearest neighbor, pixel coords

```c
vec3 center = fetch(@image, ix, iy);         // current pixel
vec3 right  = fetch(@image, ix + 1, iy);     // one pixel right
vec3 above  = fetch(@image, ix, iy - 1);     // one pixel up
```

Use `ix` and `iy` as the current pixel cursor. Best for discrete neighbor patterns: convolutions, blurs, edge detection.

### `sample(@image, u, v)`  --  bilinear, UV coords

```c
vec3 shifted = sample(@image, u + 0.01, v);       // shift right 1%
vec3 flipped = sample(@image, 1.0 - u, v);        // horizontal flip
vec3 zoomed  = sample(@image, u * 0.5 + 0.25, v * 0.5 + 0.25);  // zoom to center
```

Use normalized UV coordinates (0->1). Bilinear interpolation gives smooth results for sub-pixel offsets.

### `sample_cubic(@image, u, v)`  --  Catmull-Rom bicubic

Smoother than bilinear  --  better for distortions, warps, and effects where continuity matters. Slightly more expensive than bilinear.

```c
@OUT = sample_cubic(@image, su, sv);    // good for swirl distortion
```

### `sample_lanczos(@image, u, v)`  --  Lanczos-3

Sharpest reconstruction with minimal ringing. Best for resampling and upscaling. Most expensive of the three.

```c
@OUT = sample_lanczos(@image, u * 0.5, v);    // stretch left half
```

### `sample_mip(@image, u, v, lod)`  --  mipmap sampling

Trilinear mipmap sampling with explicit level of detail. LOD 0 = full resolution, 1 = half, 2 = quarter, etc. Cached pyramid per input. Supports per-pixel LOD for effects like tilt-shift.

```c
@OUT = sample_mip(@A, u, v, 2.5);    // blur at LOD 2.5
```

### `sample_mip_gauss(@image, u, v, lod)`  --  Gaussian-prefiltered mipmap

Same interface as `sample_mip` but with a smoother Gaussian pyramid (sigma=1.13). Better exponential blur accuracy.

```c
@OUT = sample_mip_gauss(@A, u, v, 3.0);
```

### `gauss_blur(@image, sigma)`  --  Gaussian blur

Separable Gaussian blur with replicate border padding. Kernel radius is approximately 3x sigma pixels.

```c
@OUT = gauss_blur(@A, 2.0);    // 2-pixel sigma blur
```

### `sample_grad(@image, u, v)`  --  luminance gradient

Returns a `vec2` of the luminance gradient (horizontal, vertical) via central finite differences.

```c
vec2 grad = sample_grad(@A, u, v);
float edge = length(grad);
```

### Comparison

| Function | Quality | Speed | Best for |
|----------|---------|-------|---------|
| `fetch` | Blocky | Fastest | Convolutions, discrete neighbor ops |
| `sample` | Smooth (bilinear) | Fast | General warps and sampling |
| `sample_cubic` | Smoother (bicubic) | Medium | Distortions, morphs |
| `sample_lanczos` | Sharpest | Slowest | Resampling, upscaling |
| `sample_mip` | LOD-controlled | Fast | Tilt-shift, depth blur, LOD effects |
| `gauss_blur` | Gaussian kernel | Medium | Clean image blur |

---

## Cross-frame sampling

Read pixels from a different frame in the batch. Useful for temporal effects.

### `fetch_frame(@image, frame, px, py)`  --  nearest neighbor

```c
vec3 prev = fetch_frame(@frames, fi - 1, ix, iy);    // previous frame
vec3 curr = fetch_frame(@frames, fi, ix, iy);         // current frame
vec3 next = fetch_frame(@frames, fi + 1, ix, iy);     // next frame
```

Frame indices are clamped to `[0, B-1]`  --  reading past the last frame returns the last frame.

### `sample_frame(@image, frame, u, v)`  --  bilinear

```c
vec3 ref_frame = sample_frame(@frames, 0, u, v);    // always read frame 0
```

See [Batch and Temporal Processing](Batch-and-Temporal-Processing) for temporal effect recipes.

---

## Noise functions

All noise functions return `float` (except `curl`, which returns `vec2` in 2D or `vec3` in 3D). Scale `u` and `v` by a frequency multiplier to control detail level. All noise functions accept an optional `z` parameter for 3D evaluation.

### `perlin(x, y [,z])`  --  Perlin noise

Classic gradient noise. Deterministic, C² continuous (smooth). Returns float in `[-1, 1]`.

```c
float n = perlin(u * 8.0, v * 8.0);    // 8× frequency
float remapped = n * 0.5 + 0.5;        // remap to [0, 1]
float n3d = perlin(u * 8.0, v * 8.0, fi * 0.1);  // 3D with time
```

### `simplex(x, y [,z])`  --  Simplex noise

Similar to Perlin but with fewer directional grid artifacts. Returns float in `[-1, 1]`.

```c
float n = simplex(u * 6.0, v * 6.0);
```

### `fbm(x, y [,z], octaves)`  --  Fractional Brownian Motion

Multi-octave Perlin noise. Each octave adds finer detail. `octaves` must be 1 - 10.

```c
float n = fbm(u * 4.0, v * 4.0, 6);    // 6 octaves of detail
```

Higher octaves = more detail = more compute. For most effects, 4 - 6 octaves is a good range.

### `worley_f1(x, y [,z])`  --  Worley F1 noise

Distance to the nearest cell center (Voronoi-based). Returns float ≥ 0.

```c
float n = worley_f1(u * 5.0, v * 5.0);
```

### `worley_f2(x, y [,z])`  --  Worley F2 noise

Distance to the second-nearest cell center. `worley_f2 - worley_f1` gives cell edge patterns.

```c
float edge = worley_f2(u * 5.0, v * 5.0) - worley_f1(u * 5.0, v * 5.0);
```

### `voronoi(x, y [,z])`  --  Voronoi cell noise

Returns a cell ID value for each point. Useful for tiling and cell-based patterns.

```c
float cell = voronoi(u * 6.0, v * 6.0);
```

### `curl(x, y [,z])`  --  Curl noise

Divergence-free flow field. Returns `vec2` in 2D, `vec3` in 3D. Useful for fluid-like distortions.

```c
vec2 flow = curl(u * 4.0, v * 4.0);
@OUT = sample(@A, u + flow.x * 0.02, v + flow.y * 0.02);
```

### `ridged(x, y [,z], octaves)`  --  Ridged noise

FBM variant with sharp ridges. Good for mountain ranges and rock textures.

```c
float n = ridged(u * 4.0, v * 4.0, 6);
```

### `billow(x, y [,z], octaves)`  --  Billow noise

FBM variant with soft, cloud-like billows (absolute value of Perlin, re-centered).

```c
float n = billow(u * 4.0, v * 4.0, 6);
```

### `turbulence(x, y [,z], octaves)`  --  Turbulence noise

FBM variant using absolute-value Perlin. Produces turbulent, organic-looking patterns.

```c
float n = turbulence(u * 4.0, v * 4.0, 6);
```

### `flow(x, y [,z], octaves)`  --  Flow noise

Time-varying domain-warped Perlin noise. Produces animated, flowing patterns when using `z` as a time axis.

```c
float n = flow(u * 4.0, v * 4.0, fi * 0.1, 6);
```

### `alligator(x, y [,z])`  --  Alligator noise

Layered cell noise with ridge accumulation. Produces a bumpy, organic texture resembling alligator skin.

```c
float n = alligator(u * 4.0, v * 4.0);
```

### Procedural cloud example

```c
f$frequency = 6.0;

vec3 _ref = @ref;                            // set resolution
float n = fbm(u * $frequency, v * $frequency, 6);
float cloud = smoothstep(0.3, 0.7, n * 0.5 + 0.5);

vec3 sky   = vec3(0.4, 0.6, 0.9);
vec3 white = vec3(1.0, 1.0, 1.0);
@OUT = lerp(sky, white, cloud);
```

### Procedural terrain example

```c
f$frequency = 4.0;

vec3 _ref = @ref;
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

@terrain  = color;
@heightmap = height;
```

---

## Color functions

### `luma(x)`  --  perceptual luminance

```c
float brightness = luma(@image);    // works on vec3 or vec4
```

Formula: `0.2126*R + 0.7152*G + 0.0722*B`. Returns `float`.

### `rgb2hsv(v)`  --  RGB to HSV

```c
vec3 hsv = rgb2hsv(@image.rgb);
float hue = hsv.r;          // hue [0, 1]
float sat = hsv.g;          // saturation [0, 1]
float val = hsv.b;          // value (brightness) [0, 1]
```

Input is vec3 (drop alpha first if working with vec4).

### `hsv2rgb(v)`  --  HSV to RGB

```c
vec3 shifted = vec3(fract(hsv.r + 0.1), hsv.g, hsv.b);
@OUT = hsv2rgb(shifted);
```

### Hue shift recipe

```c
f$shift = 0.0;   // 0.0 -> 1.0, wraps around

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

## Image reduction functions

Compute statistics across the entire image. Results are broadcast-friendly tensors that you can use directly in per-pixel expressions.

| Function | Returns | Description |
|----------|---------|-------------|
| `img_mean(@A)` | same type as @A | Mean of all pixels per channel |
| `img_min(@A)` | same type as @A | Minimum per channel |
| `img_max(@A)` | same type as @A | Maximum per channel |
| `img_sum(@A)` | same type as @A | Sum of all pixels per channel |
| `img_median(@A)` | same type as @A | Median per channel |

Each frame in a batch is reduced independently. Results broadcast naturally via PyTorch.

### Auto-levels

```c
vec3 lo = img_min(@image);
vec3 hi = img_max(@image);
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

- [Working with Images](Working-with-Images)  --  practical image recipes
- [Batch and Temporal Processing](Batch-and-Temporal-Processing)  --  cross-frame sampling
- [Function Reference](Function-Reference)  --  complete function signatures
