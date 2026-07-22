# TEX Fusion — compiling linked nodes together

Wire several TEX nodes together and **TEX Fusion** can compile the whole cluster into a single program, so only the last node does any work. The intermediate nodes never materialize or cache an image — exactly like a Houdini *compile block*.

The mental model stays the same as it always was: **the linked nodes transparently collapse into the terminal node.** Each stage's `@OUT` becomes a local variable feeding the next stage, and only the terminal cooks. The result is identical, pixel for pixel, to running the nodes separately.

What changed in **v0.21**: fusion used to only follow a *straight line* of nodes. Now it follows a **branching region** — merges, masks, A/B branches — because a real comp graph is a DAG, not a chain.

It's **on by default** and you can turn it off in ComfyUI's settings. When it's on, you'll see a faint box drawn around each cluster of linked TEX nodes that will be fused.

---

## Why linear-only wasn't enough

The old rule was simple: fuse a straight chain of single-image-input TEX nodes, break everywhere else. That reads fine on paper —

```
Load → TEX (warp) → TEX (grade) → TEX (vignette) → Save
```

— and it fused that perfectly. But the moment your graph *forked*, fusion stopped cold. A blend of two branches, a mask feeding a select, an A/B split that rejoins later — any of these, and the chain was "not linear," so almost nothing fused.

The trouble is that a real compositing graph is a **DAG**, and forks are the whole point. Linear-only fusion fused the boring case and gave up on the interesting one.

**What this teaches:** fusion's payoff is proportional to how much of your graph it can swallow. On a graph shaped like actual comp work, linear-only swallowed very little.

---

## What fuses now

A whole **branching region** of TEX nodes fuses into one program, as long as it:

1. traces back to a **single source image**, and
2. funnels down into a **single terminal node** (the one node everything feeds).

Inside that region you can fan out and rejoin freely. Here's the shape that now collapses into one kernel set:

```
                 ┌── TEX (blur)   ──┐
Load ── @src ────┤                  ├── TEX (merge) ── Save
                 └── TEX (sharpen) ─┘
```

One source (`Load`), two branches, one terminal (`merge`). All three TEX nodes fuse. The per-node code is ordinary TEX:

```c
// blur branch — reads the shared source @src
@OUT = (@src + sample(@src, ix + 1, iy) + sample(@src, ix - 1, iy)) / 3.0;
```

```c
// sharpen branch — also reads @src
@OUT = @src * 1.5 - 0.25;
```

```c
// merge terminal — reads @a (blur) and @b (sharpen)
f$mix = 0.5;
@OUT = lerp(@a, @b, $mix);
```

**What just happened:** the blur and sharpen `@OUT`s become two locals; the merge reads them directly. `Load` hands one image into the region, `merge` produces one image out, and the two intermediate blur/sharpen images never exist as tensors. Same pixels as running four nodes; one compiled program.

Concretely, the shapes that fuse:

| Shape | Example | Fuses? |
|-------|---------|--------|
| Straight chain | `src → A → B → C` | Yes (always did) |
| Internal fan-out that rejoins | `src → A → [B, C] → D` | Yes |
| One source feeding several branches | `Load → [blur, sharpen] → merge` | Yes |
| Mask/A-B branch off one source | `src → [grade, mask] → select` | Yes |

**What this teaches:** the region can branch however it likes internally. What matters is one image in, one node out.

---

## What still runs unfused (and that's fine)

Fusion only ever *skips* — it never produces a wrong image. A region drops out of fusion and runs as plain separate nodes whenever:

- **The merge has two different sources.** `Load A → grade` and `Load B → grade` blended together is a genuine *two-source* merge. Only one external source image is spliced into a region, so a real two-input merge stays unfused. (A single source that *forks* and rejoins is fine — that's the case above.)
- **A node has no image input** (a pure generator). It has no resolution of its own and would inherit the fused source's — so it's left standalone to keep its own output size.
- **A node's `code` or a `$param` is wired** from another node instead of typed/set on the node. Folding it would freeze the live wired value at its stale widget setting, so these nodes break the region.
- **The region is larger than 16 nodes.** That's the cap on one fused program; sub-chains inside an oversized region still fuse on their own.
- **The source feeds the terminal node directly** (rather than through the region). That's left unfused to stay safe on spatial programs.

On top of that, a few **program shapes** can't be handed from one fused stage to the next. If a node in a region does one of these, that node breaks the region:

- scatter-writing the output: `@OUT[ix, iy] = ...;`
- writing more than one output on a non-terminal node (e.g. `@OUT` **and** `@mask`);
- reading `@OUT` inside a `for`/`while` loop (its in-loop value has semantics a fused local can't reproduce);
- reading `@OUT` inside a user-defined function (the handoff local isn't in scope there);
- a handoff type that isn't an image or a mask.

In every one of these cases the worst outcome is **"runs unfused"** — never a wrong image. That's not a hope, it's a tested gate: a fused region is verified bit-exact against running its nodes sequentially, on CPU and CUDA, including through the codegen tier — the release gate holds the max difference under `1e-5`.

---

## How to enable it

ComfyUI **Settings** → search for **TEX Fusion**:

| Setting | Default | What it does |
|---------|---------|--------------|
| **TEX Fusion: Compile linked TEX nodes together** | **On** | Master switch. When on, linked regions are fused at queue time. |
| **TEX Fusion: Show grouping bubble** | On | Draws the faint box around fused regions in the canvas. |
| **TEX Fusion: Bubble as convex hull** | On | Wraps the fused nodes in a Houdini-style rounded hull. Turn off for a plain rounded rectangle. |
| **TEX Fusion: Preflight chains + HUD** | On | Validates a region *as you edit*, and shows its stage/op count on the bubble. |

Build a region of TEX nodes and queue. You'll see the bubble around it, and only the terminal node will show as "executing."

---

## The bubble tells you before you queue

With **Preflight** on (the default), TEX checks whether a linked region can actually fuse *while you edit* — not just at queue time. Two things fall out of that:

- The bubble carries a small **HUD**: how many stages it fused and roughly how many tensor ops that came to.
- If something blocks fusion — say a node in the middle reads `@OUT` inside a loop — the bubble turns **red and dashed** and names the offending node and reason. You fix it (or break the region there) before you ever hit Queue.

**What this teaches:** you used to find out a region couldn't fuse when the whole prompt failed at queue time. Now the canvas tells you up front, and an un-fusable region just quietly runs as separate nodes instead of erroring.

---

## Seeing intermediate results

Every node keeps its normal image output, so you can still preview any mid-region image — just drag that node's output to a **Preview Image**. Doing so **splits the region at that point**: the previewed node materializes its image (and leaves the bubble), while the rest stays fused. This is the same "un-compile where you tap" behavior you'd expect from a Houdini block.

---

## Fused regions reach the compile tiers

Once a region is spliced into a single program, that program is one unit for the acceleration tiers too. A fused region routes into the **`torch_compile`** and **`auto`** compile modes (keyed by the region's fingerprint), not just the interpreter — so the whole collapsed comp can be handed to inductor as one trace. On a toolchain-less box it self-falls-back to the interpreter, and `auto` measures before it commits — so leaving a fused region on `auto` never runs slower than the interpreter.

---

> **Note:** fusion happens in the ComfyUI **web UI** at queue time — the frontend detects the fusable region, preflight-compiles it, and hands the terminal the collapsed program. Prompts submitted through the headless `/prompt` API run **unfused** (correct, just not optimized).

---

## See also

- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)
- [Working with Images](Working-with-Images)
