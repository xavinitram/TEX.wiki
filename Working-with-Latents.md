# Working with Latents

TEX can process latent tensors directly  --  no decoding required. This is useful for latent-space blending, scaling, and manipulation.

---

## What's a latent in TEX

A ComfyUI LATENT is a `{"samples": tensor, ...}` dict where the tensor is `[B, C, H, W]` (channel-first). TEX automatically converts it to channel-last `[B, H, W, C]` for processing, then converts it back on output. Metadata (`noise_mask`, `batch_index`, etc.) is preserved through execution.

Latent values are **not clamped**  --  latent space typically ranges from −4 to +4 (and beyond). Do not apply `clamp(0, 1)` to latent outputs.

---

## Connecting latents

Connect any LATENT output to a `@name` socket on a TEX node. The input type is inferred automatically:

- SD1.5 / SDXL latents have 4 channels -> type `vec4`
- SD3 latents have 16 channels -> type `vec4` (first 4 accessible; 16 total reported in `ic`)

---

## Basic operations

### Scale intensity

```c
f$scale = 1.1;
@OUT = @latent * $scale;
```

Connect to `latent`, set `scale` above 1.0 to boost, below 1.0 to reduce. Output is automatically LATENT.

### Blend two latents

```c
f$blend = 0.5;
@OUT = lerp(@latent_a, @latent_b, $blend);
```

`blend = 0.0` -> all A, `blend = 1.0` -> all B. Any value in between is a weighted mix. This is a common technique for latent interpolation.

### Add noise bias

```c
f$bias = 0.05;
@OUT = @latent + $bias;
```

Shifts all latent values. Subtle changes here can affect generation output significantly.

### Channel access

```c
// Read specific latent channels
float ch0 = @latent.r;   // first channel
float ch1 = @latent.g;   // second channel
vec3 first3 = @latent.rgb;

// The ic variable tells you the channel count
// ic = 4 for SD1.5/SDXL, 16 for SD3, 0 for non-latent inputs
```

---

## The `ic` variable

`ic` is a built-in float that holds the latent channel count:

```c
// Normalize latent by its channel count
@OUT = @latent / ic;
```

Useful for writing code that adapts to different model architectures.

---

## Type inference for latents

TEX outputs LATENT automatically when:
1. Any input is a LATENT tensor, AND
2. The output expression is `vec4`

If you accidentally output `vec3` with latent inputs, the output becomes IMAGE (and your latent gets reshaped). Make sure to output `vec4`:

```c
// ✓  --  outputs LATENT
@OUT = @latent * 1.1;   // latent * float -> vec4 -> LATENT

// ✗  --  outputs IMAGE (wrong!)
@OUT = @latent.rgb;     // vec3 -> IMAGE
```

---

## Multi-output with latents

You can produce latent and non-latent outputs from the same node:

```c
f$scale = 1.1;
@scaled = @latent * $scale;           // LATENT
@preview = luma(@original_image);     // MASK (if @original_image is connected)
```

Each output's type is inferred independently.

---

## Common recipes

### Latent lerp (style interpolation)

```c
f$t = 0.5;
@OUT = lerp(@latent_content, @latent_style, $t);
```

Interpolate between two generated latents for style blending.

### Latent amplification

```c
f$strength = 1.0;
@OUT = @latent * (1.0 + $strength * 0.1);
```

Amplifies the latent signal. Stronger values = more saturated generation.

### Latent channel remap

```c
// Swap channels 0 and 1
@OUT = vec4(@latent.g, @latent.r, @latent.b, @latent.a);
```

Rearranges latent channels  --  effects are model-dependent and experimental.

---

## Gotchas

**Don't clamp latent outputs.** Latent values are not bounded to [0, 1]. Clamping will destroy information.

**1×1 procedural latents.** If you write a latent output without connecting any input, the output will be 1×1. Connect a reference latent to set the spatial dimensions.

**Resolution mismatch.** When mixing latent and image inputs, TEX uses the spatial dimensions of the first connected input. Ensure dimensions match if you're doing per-pixel operations across types.

---

## Related pages

- [Type Reference](Type-Reference)  --  output type inference
- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)  --  how type inference works
- [Working with Images](Working-with-Images)  --  image-focused operations
