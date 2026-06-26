# TEX Fusion — compiling chained nodes together

When you wire several TEX nodes in a row (image out → image in), **TEX Fusion** can compile the whole chain into a single program so only the last node does any work. The intermediate nodes never materialize or cache an image — exactly like a Houdini *compile block*.

It's **off by default** and turns on from ComfyUI's settings. When on, you'll see a faint box drawn around each chain of linked TEX nodes that will be fused.

---

## Why use it

A chain like `Load → TEX (warp) → TEX (grade) → TEX (vignette) → Save` normally runs as three separate nodes. Each one:

- compiles and runs its own program,
- materializes a full intermediate image,
- and (on GPU) the image is handed to the next node.

With fusion, the three programs are spliced into one — `@OUT` of each stage becomes a local variable feeding the next stage — and only the **terminal** node cooks. That removes the per-node overhead (fingerprinting, caching, output marshalling) for every intermediate node, and lets the optimizer work across the whole chain. The result is identical, pixel for pixel, to running the nodes separately.

---

## How to enable it

ComfyUI **Settings** → search for **TEX Fusion**:

| Setting | Default | What it does |
|---------|---------|--------------|
| **TEX Fusion: Compile linked TEX nodes together** | Off | Master switch. When on, linked chains are fused at queue time. |
| **TEX Fusion: Show grouping bubble** | On | Draws the faint box around fused chains in the canvas. |

Turn the first one on, build a chain of TEX nodes, and queue. You'll see the bubble around the chain, and only the last node will show as "executing".

---

## Seeing intermediate results

Because every node keeps its normal image output, you can still preview any mid-chain image — just drag that node's output to a **Preview Image**. Doing so **splits the chain at that point**: the previewed node materializes its image (and leaves the bubble), while the rest of the chain stays fused. This is the same "un-compile where you tap" behavior you'd expect from a Houdini block.

---

## When a chain won't fuse (and that's fine)

Fusion only applies to a **linear chain of single-image-input TEX nodes**. A chain stops being fused — and just runs as normal separate nodes — wherever:

- an intermediate output is also used somewhere else (a Preview, a Save, a non-TEX node, or a second branch);
- a node has more than one image input (e.g. a blend of two images) or more than one output;
- a node's `code` input is wired instead of typed in.

A few program shapes can't be handed from one fused stage to the next. If you fuse a chain containing one of these, the node shows a clear message telling you which node to break the chain at:

- scatter-writing the output: `@OUT[ix, iy] = ...;`
- writing more than one output (e.g. `@OUT` **and** `@mask`);
- reading `@OUT` inside a `for`/`while` loop (its in-loop value has special semantics that a fused local can't reproduce);
- a non-image/mask handoff type.

In every one of these cases the worst outcome is "runs unfused" — never a wrong image.

> **Note:** fusion happens in the ComfyUI **web UI** at queue time. Prompts submitted through the headless `/prompt` API run unfused (correct, just not optimized).

---

## See also

- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)
- [Working with Images](Working-with-Images)
