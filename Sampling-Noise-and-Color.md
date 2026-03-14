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
