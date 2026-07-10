# Examples and Recipes

Copy-paste ready examples covering common use cases. Each one is a complete, working TEX program. The `examples/` directory in the repository contains all of these as `.tex` files.

**Prefer to drag-and-drop?** The `examples/workflows/` folder has ready-to-load ComfyUI workflow `.json` files (gradient, voronoi, marble, sdf shapes, and more) — drop one onto the canvas and queue it to see TEX running end-to-end.

---

## Image effects

### Grayscale with dual output

**Problem:** Convert an image to grayscale and also output the luminance as a mask.

```c
float gray = luma(@image);

@gray_image = vec3(gray, gray, gray);   // IMAGE output
@luminance  = gray;                     // MASK output
```

**What this teaches:**
- `luma()` computes perceptual brightness
- Assigning `float` to `@name` creates a MASK output
- Assigning `vec3` creates an IMAGE output
- Multiple outputs from one node

---

### Invert

```c
@OUT = 1.0 - @image;
```

**What this teaches:** Vector subtraction broadcasts — `1.0 - vec3` works element-wise.

---

### Brightness and contrast (filmic)

**Problem:** Adjust exposure and contrast using proper photographic math.

```c
f$exposure = 0.0;   // f-stops: -3 to +3
f$contrast = 1.0;   // power contrast: 0 = flat, 2 = punchy

vec3 color = @image.rgb;
vec3 lin   = pow(color, 2.2);                              // remove sRGB gamma
vec3 safe  = min(lin, 0.9999);
vec3 scene = safe / (vec3(1.0) - safe);                   // invert Reinhard
scene      = scene * pow2($exposure);                      // exposure
scene      = 0.22 * pow(max(scene / 0.22, 0.0), $contrast);  // contrast
vec3 tm    = scene / (scene + 1.0);                        // Reinhard
@OUT       = clamp(pow(tm, 1.0 / 2.2), 0.0, 1.0);        // re-apply gamma
```

**What this teaches:**
- `pow2(x)` = 2^x, perfect for f-stop math
- `pow(a, b)` for gamma correction
- Chaining color space transforms
- `clamp` at the output for safety

---

### Channel swap

```c
@OUT = vec3(@image.b, @image.g, @image.r);
```

**What this teaches:** Swizzle access and vec3 constructor.

---

### Threshold mask (hard and soft)

```c
f$threshold = 0.5;

float gray = luma(@image);
@hard_mask = step($threshold, gray);
@soft_mask = smoothstep($threshold - 0.1, $threshold + 0.1, gray);
```

**What this teaches:**
- `step()` for hard thresholds
- `smoothstep()` for anti-aliased transitions
- Two outputs with different characters

---

### Vignette

```c
f$strength = 1.0;

float cx = u - 0.5;
float cy = v - 0.5;
float dist = sqrt(cx * cx + cy * cy);
float falloff = 1.0 - smoothstep(0.3, 0.7, dist * $strength);

@darkened      = @image * vec3(falloff);
@vignette_mask = falloff;
```

**What this teaches:**
- Using `u`/`v` for radial patterns
- `smoothstep` for a soft falloff edge
- `$strength` parameter with sensible default

---

### Hue shift

```c
f$shift = 0.0;

vec3 hsv = rgb2hsv(@image.rgb);
vec3 shifted = vec3(fract(hsv.r + $shift), hsv.g, hsv.b);
@OUT = hsv2rgb(shifted);
```

**What this teaches:**
- `rgb2hsv()` / `hsv2rgb()` for color space conversion
- `fract()` for hue wrapping (keeps it in [0, 1])
- Channel access `.r`, `.g`, `.b` on vectors

---

### Mask from color (green screen keying)

```c
f$tolerance = 0.3;
vec3 target = vec3(0.2, 0.8, 0.2);    // green screen color

vec3 diff = @image.rgb - target;
float dist = length(diff);
@OUT = 1.0 - smoothstep($tolerance * 0.5, $tolerance, dist);
```

**What this teaches:**
- `length()` for color distance
- `smoothstep` for soft keying
- Vector subtraction for color comparison

---

### Chromatic aberration

```c
f$strength = 0.005;

float cx = u - 0.5;
float cy = v - 0.5;

float r = sample(@image, 0.5 + cx * (1.0 + $strength), 0.5 + cy * (1.0 + $strength)).r;
float g = sample(@image, u, v).g;
float b = sample(@image, 0.5 + cx * (1.0 - $strength), 0.5 + cy * (1.0 - $strength)).b;

@OUT = vec3(r, g, b);
```

**What this teaches:**
- `sample()` for sub-pixel UV sampling
- Per-channel sampling at different coordinates
- Radial offset math from center

---

### Swirl distortion

```c
f$strength = 3.0;

float cx = u - 0.5;
float cy = v - 0.5;
float dist  = sqrt(cx * cx + cy * cy);
float angle = $strength * (1.0 - smoothstep(0.0, 0.5, dist));

float cosA = cos(angle);
float sinA = sin(angle);
float su = (cx * cosA - cy * sinA) + 0.5;
float sv = (cx * sinA + cy * cosA) + 0.5;

@OUT = sample_cubic(@image, su, sv);
```

**What this teaches:**
- Rotation math in UV space
- `sample_cubic()` for smooth distortions
- Combining radial distance with angular rotation

---

### Auto-levels

```c
vec4 lo = img_min(@image);
vec4 hi = img_max(@image);
@OUT = (@image - lo) / max(hi - lo, 0.001);
```

**What this teaches:**
- `img_min()` / `img_max()` for whole-image statistics
- Broadcasting: subtraction and division with a per-channel constant
- `max(..., 0.001)` to prevent division by zero

---

### Blend two images

```c
f$blend = 0.5;
@OUT = lerp(@base, @overlay, $blend);
```

Or with a mask:

```c
@OUT = lerp(@base, @overlay, @blend_mask);
```

---

### Conditional: warm shadows / cool highlights

```c
float brightness = luma(@image);

if (brightness < 0.5) {
    float warmth = (0.5 - brightness) * 0.2;
    @OUT = vec3(
        clamp(@image.r + warmth, 0.0, 1.0),
        @image.g,
        clamp(@image.b - warmth, 0.0, 1.0)
    );
} else {
    float coolness = (brightness - 0.5) * 0.2;
    @OUT = vec3(
        clamp(@image.r - coolness, 0.0, 1.0),
        @image.g,
        clamp(@image.b + coolness, 0.0, 1.0)
    );
}
```

---

### Box blur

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

**What this teaches:** Nested `for` loops with `fetch()`, accumulating neighbor values.

---

### Sharpen (unsharp mask)

```c
vec4 center = fetch(@image, ix, iy);
vec4 top    = fetch(@image, ix, iy - 1);
vec4 bottom = fetch(@image, ix, iy + 1);
vec4 left   = fetch(@image, ix - 1, iy);
vec4 right  = fetch(@image, ix + 1, iy);

@OUT = clamp(center * 5.0 - top - bottom - left - right, 0.0, 1.0);
```

---

### Sobel edge detection

```c
float gx = 0.0; float gy = 0.0;

gx += luma(fetch(@image, ix-1, iy-1)) * -1.0;
gx += luma(fetch(@image, ix+1, iy-1)) *  1.0;
gx += luma(fetch(@image, ix-1, iy  )) * -2.0;
gx += luma(fetch(@image, ix+1, iy  )) *  2.0;
gx += luma(fetch(@image, ix-1, iy+1)) * -1.0;
gx += luma(fetch(@image, ix+1, iy+1)) *  1.0;

gy += luma(fetch(@image, ix-1, iy-1)) * -1.0;
gy += luma(fetch(@image, ix,   iy-1)) * -2.0;
gy += luma(fetch(@image, ix+1, iy-1)) * -1.0;
gy += luma(fetch(@image, ix-1, iy+1)) *  1.0;
gy += luma(fetch(@image, ix,   iy+1)) *  2.0;
gy += luma(fetch(@image, ix+1, iy+1)) *  1.0;

float edge = clamp(sqrt(gx*gx + gy*gy), 0.0, 1.0);
@edges      = vec3(edge, edge, edge);
@edge_mask  = edge;
```

---

### 3×3 median filter (vec4 array)

```c
vec4 samples[9];
int idx = 0;
for (int dy = -1; dy <= 1; dy++) {
    for (int dx = -1; dx <= 1; dx++) {
        samples[idx] = fetch(@image, ix + dx, iy + dy);
        idx++;
    }
}
@OUT = median(samples);
```

**What this teaches:** Vec4 arrays, loop population, `median()` on arrays.

---

### Pixelate (mosaic effect)

```c
f$block_size = 16.0;

float bx = $block_size / iw;
float by = $block_size / ih;
float su = floor(u / bx) * bx;
float sv = floor(v / by) * by;

@OUT = sample(@image, su, sv);
```

---

## Procedural

### UV gradient

```c
vec4 _ref = @ref;        // resolution anchor
@OUT = vec3(u, v, 1.0 - u);
```

### Radial gradient

```c
vec4 _ref = @ref;
float dist = hypot(u - 0.5, v - 0.5);
float grad = 1.0 - smoothstep(0.0, 0.5, dist);
@OUT = vec3(grad, grad, grad);
```

### Perlin cloud

```c
f$frequency = 6.0;
vec4 _ref = @ref;
float n = fbm(u * $frequency, v * $frequency, 6);
float cloud = smoothstep(0.3, 0.7, n * 0.5 + 0.5);
@OUT = lerp(vec3(0.4, 0.6, 0.9), vec3(1.0), cloud);
```

### Simplex terrain (multi-output)

```c
f$frequency = 4.0;
vec4 _ref = @ref;
float height = simplex(u * $frequency, v * $frequency) * 0.5 + 0.5;
height += simplex(u * $frequency * 2.0, v * $frequency * 2.0) * 0.25;
height = clamp(height, 0.0, 1.0);

vec3 color = vec3(0.1, 0.3, 0.7);   // water
if (height > 0.35) { color = lerp(color, vec3(0.2, 0.6, 0.15), smoothstep(0.35, 0.45, height)); }
if (height > 0.55) { color = lerp(color, vec3(0.5, 0.45, 0.4), smoothstep(0.55, 0.70, height)); }
if (height > 0.80) { color = lerp(color, vec3(0.95, 0.95, 1.0), smoothstep(0.80, 0.90, height)); }

@terrain   = vec4(color, 1.0);
@heightmap = height;
```

---

## Latent

### Scale latent intensity

```c
f$scale = 1.1;
@OUT = @latent * $scale;
```

### Blend two latents

```c
f$blend = 0.5;
@OUT = lerp(@latent_a, @latent_b, $blend);
```

---

## Temporal

### 3-frame temporal average (flicker reduction)

```c
vec4 prev = fetch_frame(@frames, fi - 1, ix, iy);
vec4 curr = fetch_frame(@frames, fi,     ix, iy);
vec4 next = fetch_frame(@frames, fi + 1, ix, iy);
@OUT = (prev + curr + next) / 3.0;
```

### Motion detection

```c
vec4 curr = fetch_frame(@frames, fi, ix, iy);
vec4 prev = fetch_frame(@frames, max(fi - 1, 0), ix, iy);
float motion = clamp(luma(abs(curr - prev).rgb) * 4.0, 0.0, 1.0);
@OUT = vec3(motion, motion, motion);
```

---

## Strings

### Build a sanitized filename

```c
s$prefix = "image";
s$suffix = ".png";
@OUT = sanitize_filename($prefix + "_processed_" + $suffix);
```

### Normalize a tag

```c
@OUT = lower(strip(@text));
```

---

## Related pages

- [Working with Images](Working-with-Images) — deeper image processing coverage
- [Sampling, Noise, and Color](Sampling-Noise-and-Color) — noise and sampling functions
- [Batch and Temporal Processing](Batch-and-Temporal-Processing) — temporal effects
- [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices) — array-based filters
