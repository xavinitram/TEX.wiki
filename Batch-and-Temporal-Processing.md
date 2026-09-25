# Batch and Temporal Processing

TEX processes all frames in an image batch simultaneously. Built-in variables let each pixel know which frame it belongs to, and cross-frame sampling functions let you read pixels from other frames. This makes temporal effects — fades, blends, motion detection — straightforward to write.

---

## How batches work

When you connect a multi-frame image (batch) to a TEX node, all frames pass through simultaneously. TEX doesn't loop over frames in Python — it vectorizes across both the spatial `[H, W]` and batch `[B]` dimensions at once.

This means:
- A single TEX program processes an entire animation in one call
- Per-pixel code automatically applies to every frame
- Frame-aware code uses `fi` and `fn` to differentiate frames

---

## Built-in temporal variables

| Variable | Type | Description |
|----------|------|-------------|
| `fi` | float | Current frame index, 0 to B-1 (per-pixel — each pixel knows its frame) |
| `fn` | float | Total frame count (scalar) |

Both are available in any TEX program that has image/latent inputs.

---

## Basic frame-aware effects

### Fade in over sequence

```c
@OUT = @image * (fi / max(fn - 1.0, 1.0));
```

Frame 0 is black, the last frame is the original brightness. `max(fn - 1, 1)` prevents division by zero for single-frame inputs.

### Fade out

```c
@OUT = @image * (1.0 - fi / max(fn - 1.0, 1.0));
```

### Time-based gradient (varies per frame)

```c
float t = fi / max(fn - 1.0, 1.0);   // 0.0 → 1.0 across batch
@OUT = lerp(vec3(0.0, 0.2, 0.8), vec3(1.0, 0.5, 0.0), t);
```

---

## Cross-frame sampling

Read pixels from a different frame using pixel coordinates or UV coordinates.

### `fetch_frame(@image, frame, px, py)` — nearest neighbor

```c
vec4 prev = fetch_frame(@frames, fi - 1, ix, iy);
vec4 curr = fetch_frame(@frames, fi, ix, iy);
vec4 next = fetch_frame(@frames, fi + 1, ix, iy);
```

Frame indices are clamped to `[0, B-1]`. Reading `fi - 1` on frame 0 returns frame 0. Reading `fi + 1` on the last frame returns the last frame.

### `sample_frame(@image, frame, u, v)` — bilinear

```c
vec4 reference = sample_frame(@frames, 0, u, v);   // always read frame 0
```

There are also host-source twins, `fetch_time(source, t, px, py)` and `sample_time(source, t, u,
v)`, that read a frame the current batch doesn't contain — useful for reading "one frame ahead"
of a video the node hasn't been handed yet. They need a registered `FrameProvider`, which the
stock ComfyUI node doesn't set up; see [Running TEX Standalone](Running-TEX-Standalone) if you're
building a host that does.

---

## Recipes

### 3-frame temporal average (noise reduction)

```c
vec4 prev = fetch_frame(@frames, fi - 1, ix, iy);
vec4 curr = fetch_frame(@frames, fi, ix, iy);
vec4 next = fetch_frame(@frames, fi + 1, ix, iy);

@OUT = (prev + curr + next) / 3.0;
```

Reduces per-frame noise (flicker) by averaging three consecutive frames. Effective on noisy video or AI-generated animation.

### Motion detection

```c
vec4 curr = fetch_frame(@frames, fi, ix, iy);
vec4 prev = fetch_frame(@frames, max(fi - 1, 0), ix, iy);
vec4 diff = abs(curr - prev);

float motion = clamp(luma(diff.rgb) * 4.0, 0.0, 1.0);
@OUT = vec3(motion, motion, motion);
```

Bright pixels indicate changed regions between frames. `max(fi - 1, 0)` prevents negative frame indices on frame 0.

### Reference-frame composite (overlay first frame)

```c
f$blend = 0.3;
vec4 first = fetch_frame(@frames, 0, ix, iy);
vec4 curr  = fetch_frame(@frames, fi, ix, iy);
@OUT = lerp(curr, first, $blend);
```

Blends the current frame with frame 0 — useful for ghosting or reference-frame effects.

### Frame difference mask

```c
f$threshold = 0.1;
vec4 curr = fetch_frame(@frames, fi, ix, iy);
vec4 prev = fetch_frame(@frames, max(fi - 1, 0), ix, iy);

float change = luma(abs(curr - prev).rgb);
@changed = step($threshold, change);    // binary mask of changed regions
@overlay = curr;                        // pass through current frame
```

Two outputs: the change mask and the original frame.

---

## Single-frame behavior

A single image has B=1: `fi = 0`, `fn = 1`. All temporal code works on single images — the boundary clamping means `fetch_frame(@A, fi - 1, ix, iy)` returns the same frame as `fetch_frame(@A, fi, ix, iy)`. No errors, no special casing.

---

## Performance note

TEX processes the entire batch in a single PyTorch call. For a 24-frame batch at 512×512, the execution time is roughly comparable to processing a single large image. GPU execution scales well with batch size.

---

## Related pages

- [Working with Images](Working-with-Images) — single-frame image operations
- [Sampling, Noise, and Color](Sampling-Noise-and-Color) — sampling function reference
- [Function Reference](Function-Reference) — `fetch_frame`, `sample_frame` signatures
