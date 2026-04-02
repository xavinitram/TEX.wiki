# Working with Images

This page covers the patterns you'll use most often when processing images in TEX: reading, transforming, sampling neighbors, combining images, and producing masks.

---

## Image basics

Images in ComfyUI are `vec3` tensors (RGB). Reading an image gives you the full color vector at each pixel:

```c
vec3 color = @image;        // vec3 = RGB (standard ComfyUI image)
float r = @image.r;         // single channel
vec3 rgb = @image.rgb;      // explicit 3-channel access
```

Images are in `[0, 1]` range by convention. Operations that might take values outside this range should be clamped before output:

```c
@OUT = clamp(some_operation, 0.0, 1.0);
```

---

## Common patterns

### Grayscale

```c
float gray = luma(@image);
@gray_image = vec3(gray, gray, gray);
@luminance = gray;           // also outputs as MASK
```

`luma()` computes perceptual luminance: `0.2126*R + 0.7152*G + 0.0722*B`.

### Invert

```c
@OUT = 1.0 - @image;
```

Or channel by channel:

```c
@OUT = vec3(1.0 - @image.r, 1.0 - @image.g, 1.0 - @image.b);
```

### Brightness / exposure

```c
f$exposure = 0.0;         // in f-stops
@OUT = @image * pow2($exposure);
```

`pow2(x)` = 2^x, so `pow2(1.0)` = 2× brightness, `pow2(-1.0)` = 0.5×.

### Contrast

```c
f$contrast = 1.0;
float pivot = 0.5;
@OUT = clamp(pivot + ($contrast * (@image - pivot)), 0.0, 1.0);
```

### Blend two images

```c
f$blend = 0.5;
@OUT = lerp(@base, @overlay, $blend);
```

Or use a mask to control the blend per-pixel:

```c
@OUT = lerp(@base, @overlay, @blend_mask);
```

(`lerp` and `mix` are aliases  --  they are identical.)

### Channel operations

```c
// Swap channels
@OUT = vec3(@image.b, @image.g, @image.r);

// Isolate one channel
@OUT = vec3(@image.r, 0.0, 0.0);

// Extract alpha as mask
@mask = @image.a;
```

---

## Thresholds and masks

```c
f$threshold = 0.5;
float gray = luma(@image);
@mask = step($threshold, gray);          // hard threshold
@soft_mask = smoothstep($threshold - 0.1, $threshold + 0.1, gray);  // soft
```

`step(edge, x)` returns 0.0 if `x < edge`, 1.0 otherwise.
`smoothstep(lo, hi, x)` returns a smooth S-curve between 0 and 1.

---

## Neighbor sampling

TEX provides two functions for reading neighboring pixels:

### `fetch(@image, px, py)`  --  nearest neighbor at integer pixel coords

```c
vec3 left  = fetch(@image, ix - 1, iy);
vec3 right = fetch(@image, ix + 1, iy);
```

Out-of-bounds coordinates are clamped to the image edge. Use `ix` and `iy` as the pixel cursor.

### `sample(@image, u, v)`  --  bilinear at normalized UV coords

```c
float offset = 0.01;
vec3 shifted = sample(@image, u + offset, v);   // shift right by 1%
```

Also available: `sample_cubic()` (Catmull-Rom, smoother), `sample_lanczos()` (Lanczos-3, sharpest), `sample_mip()` (mipmap with LOD), and `gauss_blur()` (separable Gaussian blur).

---

## Box blur

```c
i$radius = 2;
vec3 total = vec3(0.0);
float count = 0.0;

for (int dy = -$radius; dy <= $radius; dy++) {
    for (int dx = -$radius; dx <= $radius; dx++) {
        total += fetch(@image, ix + dx, iy + dy);
        count += 1.0;
    }
}
@OUT = total / count;
```

Radius 1 = 3×3, radius 2 = 5×5, radius 3 = 7×7.

> For large radii, `gauss_blur(@image, sigma)` is faster and produces smoother results.

---

## Sharpening

Unsharp mask using a simple Laplacian:

```c
vec3 center = fetch(@image, ix, iy);
vec3 top    = fetch(@image, ix, iy - 1);
vec3 bottom = fetch(@image, ix, iy + 1);
vec3 left   = fetch(@image, ix - 1, iy);
vec3 right  = fetch(@image, ix + 1, iy);

vec3 sharp = center * 5.0 - top - bottom - left - right;
@OUT = clamp(sharp, 0.0, 1.0);
```

---

## Edge detection (Sobel)

```c
float gx = 0.0;
float gy = 0.0;

gx += luma(fetch(@image, ix - 1, iy - 1)) * -1.0;
gx += luma(fetch(@image, ix + 1, iy - 1)) *  1.0;
gx += luma(fetch(@image, ix - 1, iy    )) * -2.0;
gx += luma(fetch(@image, ix + 1, iy    )) *  2.0;
gx += luma(fetch(@image, ix - 1, iy + 1)) * -1.0;
gx += luma(fetch(@image, ix + 1, iy + 1)) *  1.0;

gy += luma(fetch(@image, ix - 1, iy - 1)) * -1.0;
gy += luma(fetch(@image, ix,     iy - 1)) * -2.0;
gy += luma(fetch(@image, ix + 1, iy - 1)) * -1.0;
gy += luma(fetch(@image, ix - 1, iy + 1)) *  1.0;
gy += luma(fetch(@image, ix,     iy + 1)) *  2.0;
gy += luma(fetch(@image, ix + 1, iy + 1)) *  1.0;

float edge = clamp(sqrt(gx * gx + gy * gy), 0.0, 1.0);
@edges = vec3(edge, edge, edge);
@edge_mask = edge;
```

---

## Auto-levels

Normalize image to the full [0, 1] range per channel:

```c
vec3 lo = img_min(@image);
vec3 hi = img_max(@image);
@OUT = (@image - lo) / max(hi - lo, 0.001);
```

`img_min` and `img_max` compute per-channel min/max across the whole image. The small `max(hi - lo, 0.001)` prevents division by zero.

---

## Color conversions

```c
// RGB ↔ HSV
vec3 hsv = rgb2hsv(@image.rgb);
float h = hsv.r;   // hue
float s = hsv.g;   // saturation
float val = hsv.b;  // value (brightness)

// Hue shift
f$shift = 0.1;
vec3 shifted_hsv = vec3(fract(hsv.r + $shift), hsv.g, hsv.b);
@OUT = hsv2rgb(shifted_hsv);
```

`hsv.r` is the hue channel in this example  --  `.r` just means "first component."

---

## Vignette (multi-output example)

```c
f$strength = 1.0;

float cx = u - 0.5;
float cy = v - 0.5;
float dist = sqrt(cx * cx + cy * cy);
float falloff = 1.0 - smoothstep(0.3, 0.7, dist * $strength);

@darkened = @image * vec3(falloff);
@vignette_mask = falloff;
```

Produces two outputs: the darkened image and the vignette mask.

---

## Chromatic aberration

```c
f$strength = 0.005;

float cx = u - 0.5;
float cy = v - 0.5;

float r = sample(@image, 0.5 + cx * (1.0 + $strength), 0.5 + cy * (1.0 + $strength)).r;
float g = sample(@image, u, v).g;
float b = sample(@image, 0.5 + cx * (1.0 - $strength), 0.5 + cy * (1.0 - $strength)).b;

@OUT = vec3(r, g, b);
```

---

## Distortion (swirl)

```c
f$strength = 3.0;

float cx = u - 0.5;
float cy = v - 0.5;
float dist = sqrt(cx * cx + cy * cy);
float angle = $strength * (1.0 - smoothstep(0.0, 0.5, dist));

float cosA = cos(angle);
float sinA = sin(angle);
float su = (cx * cosA - cy * sinA) + 0.5;
float sv = (cx * sinA + cy * cosA) + 0.5;

@OUT = sample_cubic(@image, su, sv);
```

---

## Procedural content (no image input)

For generated images, connect a reference image to set resolution:

```c
vec3 _ref = @ref;          // resolution anchor  --  value unused
@OUT = vec3(u, v, 1.0 - u);   // UV gradient
```

---

## Related pages

- [Sampling, Noise, and Color](Sampling-Noise-and-Color)  --  sampling functions, noise, HSV
- [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices)  --  median filters, array operations
- [Batch and Temporal Processing](Batch-and-Temporal-Processing)  --  multi-frame effects
- [Function Reference](Function-Reference)  --  complete function list
