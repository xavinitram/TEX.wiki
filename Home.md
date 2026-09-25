# TEX — Tensor Expression Language for ComfyUI

**TEX Wrangle** lets you write compact per-pixel code in ComfyUI. Instead of wiring ten nodes to do a brightness adjustment or a blend, you write three lines and move on.

---

## What TEX is

TEX is a domain-specific language for image processing, embedded directly in a ComfyUI node. Think Houdini VEX or Nuke BlinkScript, but lighter — no C++, no kernel compilation, no boilerplate. Just code, sockets, and tensors.

You write expressions. TEX compiles them to PyTorch and runs them on every pixel in parallel, automatically. GPU support included.

```c
// Grayscale — one line
float gray = luma(@image);
@OUT = vec3(gray, gray, gray);
```

The `@image` reference becomes an input socket on the node. `@OUT` is the output. Connect, queue, done.

---

## Where it sits in your workflow

ComfyUI's strength is composing visual pipelines from nodes. That breaks down when the logic you need is *conditional*, *mathematical*, or *per-pixel* in ways that standard nodes don't cover. Options today:

| Approach | Effort | Flexibility |
|----------|--------|-------------|
| Wire 10+ math nodes | High | Moderate |
| Write a custom Python node | High | Full |
| Write a TEX node | **Low** | **Full** |

TEX is the third option. You get full per-pixel control, static typing, a 157-function standard library, GPU execution, and auto-created input/output sockets — without leaving the graph.

---

## What TEX is good at

- **Per-pixel effects** — brightness, contrast, color grading, inversion, blending
- **Procedural generation** — gradients, noise patterns, terrain, masks
- **Neighbor sampling** — blurs, sharpening, edge detection, distortion
- **Latent manipulation** — scale, blend, or remap latent tensors directly
- **String processing** — build filenames, normalize tags, format output
- **Multi-output logic** — produce an image and a mask from a single node
- **Temporal effects** — blend across frames, detect motion in batches

---

## The one-minute pitch

Write `@image` and a socket appears. Write `@OUT = ...` and an output appears. Declare `f$strength = 0.5;` and a slider appears. Everything else — input types, output types, compilation, caching — is automatic.

```c
f$strength = 1.0;
float cx = u - 0.5;
float cy = v - 0.5;
float dist = sqrt(cx * cx + cy * cy);
float falloff = 1.0 - smoothstep(0.3, 0.7, dist * $strength);

@darkened = @image * vec3(falloff);
@vignette_mask = falloff;
```

Two outputs, one parameter, one node. The equivalent node graph would take a while to build and a lot longer to understand.

---

## Quick links

| I want to… | Go to |
|------------|-------|
| Get running in 5 minutes | [Learn TEX in 5 Minutes](Learn-TEX-in-5-Minutes) |
| Install TEX | [Installation](Installation) |
| Understand the syntax | [Language Basics](Language-Basics) |
| Learn about `@` and `$` | [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters) |
| Browse example code | [Examples and Recipes](Examples-and-Recipes) |
| Look up a function | [Function Reference](Function-Reference) |
| Look up a type | [Type Reference](Type-Reference) |
| Fix an error | [Troubleshooting](Troubleshooting) |
| Bundle code into a shareable tool | [Tools](Tools) |
| Make a slider scrub feel instant | [Interactive Cooking](Interactive-Cooking) |
| Run TEX outside ComfyUI | [Running TEX Standalone](Running-TEX-Standalone) |

---

## Language at a glance

```c
// Types: float, int, vec3, vec4, string — plus arrays and matrices
float brightness = luma(@image);

// @ references create input sockets automatically
vec4 blended = lerp(@base, @overlay, 0.5);

// $ parameters create widget sliders
f$threshold = 0.5;
@mask = step($threshold, brightness);

// Built-in UV coordinates, pixel coords, image size
float radial = length(vec3(u - 0.5, v - 0.5, 0.0));

// if/else is vectorized — both branches run, result selected per-pixel
if (brightness > 0.5) {
    @OUT = vec3(1.0, 0.8, 0.2);
} else {
    @OUT = @image;
}

// Multiple outputs — any @name = expr creates an output socket
@result = blended;
@debug_mask = brightness;
```

---

## Performance

At 512×512 on CPU: ~3ms first run, **~0.7ms cached**. Compilation results are stored in a two-tier cache (in-memory LRU + disk) that survives ComfyUI restarts. GPU execution scales with your card.

Image and mask outputs stay on their compute device — a GPU output stays on the GPU — so a chain of TEX nodes avoids CPU↔GPU round-trips (terminal Save/Preview nodes move to CPU themselves). Linked chains can also be compiled together so only the last node runs; see [TEX Fusion](TEX-Fusion).

---

> **New here?** Start with [Learn TEX in 5 Minutes](Learn-TEX-in-5-Minutes) — you'll be writing real code in the first minute.
