# Speed, Precision, and Debugging

Your code is only half the node. The other half is a handful of small controls that decide **where** it runs, **how fast**, at **what precision**, and how you **see what it's doing**. You can ignore all of them and TEX just works — but when you want more speed, you're pushing big frames, or you're chasing a weird result, this is the page.

---

## The node's controls

Below the code editor are four optional widgets:

| Widget | Options | Default | What it does |
|--------|---------|---------|--------------|
| `device` | auto · cpu · cuda | **auto** | Where the math runs. `auto` follows your input tensors — usually what you want. |
| `compile_mode` | none · auto · torch_compile · cuda_graph | **none** | How hard TEX tries to accelerate. See below. |
| `precision` | fp32 · auto · fp16 | **fp32** | Number precision. `fp32` is exact; the others trade a little accuracy for speed. |
| `debug_nan_highlight` | on / off | **off** | Paints broken pixels bright colors so you can spot them. |

The honest summary: **leave them all on their defaults** and everything is correct and reasonably fast. Reach for them only when you have a reason.

---

## Making it faster

TEX already compiles your code to fused PyTorch and runs every pixel in parallel, so the interpreter default (`compile_mode = none`) is quick. The other modes squeeze out more in specific situations:

- **`cuda_graph`** — the big one for small programs on a GPU. It records the whole cook as a CUDA graph and replays it, skipping per-kernel launch overhead. Great for lots of little operations at moderate resolution; it needs a GPU but **no extra install**. It quietly bows out (falls back to the normal path) when it wouldn't help, so it's safe to leave on. A per-pixel `if`/`?:` doesn't block capture by itself, but a few things do — reading a value that can't be re-supplied on replay, or a program the capture gate otherwise declines. If you hit that ceiling and your branch is really just "pick a value," `select(cond, a, b)` computes both arms (same cost as the `if`) but performs no host sync, so it stays capturable in cases an equivalent `if`/`?:` might not.
- **`torch_compile` / `auto`** — JIT-compiles through TorchInductor. These give a GPU speedup **only if Triton is installed**, which it usually isn't on Windows. Without it, they fall back to the interpreter on CUDA (no harm, no gain). On CPU it works but the first compile is slow and often isn't worth it for small programs. `auto` trials it in the background and only commits on a *measured* win — and even a blindly-selected `torch_compile` gets its first few warm cooks timed and is thrown out if it's slower than the plain interpreter.

Not sure what your machine can actually do? Open **TEX Doctor** (below) — it tells you whether Triton and a C++ compiler are present, and which mode each setting will really use.

### Precision: `fp32` vs `auto` vs `fp16`

- **`fp32`** (default) — full precision. Always correct. Start here.
- **`auto`** — *experimental, accuracy-safe.* TEX runs a quick condition-number check on your program and only uses fp16 where it can prove the result stays accurate (smooth pointwise math, CUDA, at or above the arch's fp16 resolution floor). Everything risky stays fp32, and a per-cook safety net re-runs in fp32 if anything slips through. Think of it as a **convenience that never hurts accuracy** rather than a guaranteed speedup.
- **`fp16`** — *expert.* Forces half precision everywhere for the raw ~1.3–1.5× win, with **no safety net**. Coordinates and sampling stay fp32, but threshold/branch/amplifying programs can diverge or go NaN. Use only when you know your program is smooth and you've checked the output.

That "resolution floor" isn't a fixed number — it depends on your GPU. See [Which GPU are you actually on?](#which-gpu-are-you-actually-on) below.

---

## When the frame gets big

Everything above is about going faster on ordinary frames. This section is about *not falling over* on extraordinary ones — 8K plates, deep node graphs, tight VRAM. You mostly won't notice these features until you need them, which is the point.

### Tiling a blur that couldn't tile

Neighbour-sampling programs — a `gauss_blur`, an `erode`, a `dilate` — are exactly the ones that eat VRAM at 8K, and they're also the ones a naive tiler can't split: cut a blur into strips and the seams read the wrong neighbours. So the old rule was blunt — anything that isn't strictly per-pixel cooks whole-frame, and a big enough blur just **runs out of memory**.

As of v0.27 that class tiles too, with a **halo**. Each strip is cooked over a grown neighbourhood (`ROI ⊕ halo`, where the halo is `ceil(3·sigma)` for a Gaussian) and then cropped, so an interior pixel reads the same neighbours it would have in the whole-frame cook. The result is **bit-exact** against the untiled version (verified on CPU and CUDA — exact for morphology, under 1e-5 for the blur).

You don't turn this on. It's a backstop on the out-of-memory ladder: if a big blur would OOM whole-frame, TEX now tiles it instead of failing. A couple of honest limits:

- **Only the bounded-neighbourhood class** tiles this way (blur / erode / dilate). Global reductions and arbitrary gathers still cook whole-frame — that's the correct choice, not a missing feature.
- **Tiled cooks run on the interpreter tier** (the compiled tiers fall back for now). Routing tiled cooks through codegen is a documented follow-up.
- On Windows, the strip planner caps each strip's estimated cook time under the display driver's ~2s watchdog (WDDM TDR), so a giant blur doesn't trip a driver reset mid-cook.

### The cache governor

TEX keeps several caches on the GPU — compiled stdlib pyramids, recorded CUDA graphs, a frame-result cache, and more. Historically each held its own slice of VRAM and **none of them knew about the others**, so on a tight card their independent caps could sum past what you actually have.

v0.27 adds a **cache governor**: one budget (around 40% of free VRAM) that all the caches answer to. Under pressure it evicts cheapest-to-rebuild first — stdlib pyramids, then the frame cache, then CUDA graphs — and it's careful never to free memory a live CUDA graph is still using.

This one is **opt-in / host-armed** — a standalone host or a memory-tight setup switches it on. On the stock ComfyUI node the existing per-cook cache budget still applies, so you're not unprotected; the governor is the stronger, whole-graph version for hosts that want it.

---

## Which GPU are you actually on?

Here's the honesty part. Every speed heuristic in TEX — when `cuda_graph` wins, when fp16 starts paying off — is a *measured* constant, and those measurements have to be taken on a real card. For a long time there was exactly one: an **RTX 2080 SUPER (Turing, sm_75)**.

As of v0.20, there are two. The whole measurement kit was re-run on a **Blackwell card (RTX 5070 Ti Laptop, sm_120)**, and TEX now carries a **per-architecture gate profile** — each verified GPU gets the constants its own numbers justified, and everything else keeps the Turing calibration unchanged. TEX never silently auto-tunes to a card it hasn't measured; the profiles are repo-committed measurements so reports stay comparable.

What actually moved between the two verified cards:

| Gate | Turing (sm_75) | Blackwell (sm_120) | Why |
|------|----------------|--------------------|-----|
| `cuda_graph` low-op ceiling | wins up to 512² | wins up to **1024²** | Measured a 1.66× win at 1024² where the Turing gate had (correctly, for Turing) declined. |
| fp16 resolution floor | pays off at 1024² | pays off at **2048²** | Node-path fp16 at 1024² measured a real **0.80× loss** on Blackwell — the cast-in/cast-out ate the kernel win. |

And a few things that measured *worse* than the marketing and so were **not** shipped — the honest column:

- **TF32** — about 1.0× on Blackwell. TEX's op mix (elementwise, broadcast matvec, depthwise conv) never touches the tensor cores TF32 accelerates, so it's inert. The generic "1.5–2.5× on Ampere+" claim just doesn't transfer to TEX workloads.
- **CUDA graphs above 1024²** — 0.80–0.99× at 2048²+. The hard cap stays.

The practical upshot: if you're on a Turing or Blackwell card, the gates already fit you. On anything else, TEX uses the conservative Turing numbers and tells you so — see `validate-hw` below to check whether they hold on *your* card.

---

## Mixed CPU/GPU chains

If a CPU-cooked TEX node feeds a CUDA-cooked one (or vice versa), there's exactly **one** device copy at the boundary — no round-trips. Image and mask outputs stay on their compute device, and the next node's `auto` follows the incoming tensor, so a same-device handoff skips the copy entirely.

Since v0.20 that one unavoidable copy is also **scheduled** instead of blocking. A CPU cook with a CUDA card present writes its outputs into page-locked memory, and the downstream CUDA node ingests them non-blocking — the DMA rides in the background while Python does its other setup work, and the first kernel waits exactly until the copy lands. It's bit-identical (the standard DataLoader pattern), and all-CPU or all-GPU chains are untouched. Measured on a mixed CPU→CUDA chain (RTX 5070 Ti Laptop): **1.10× at 1024²**, **1.41× at 2048²**. The full design note is in `docs/xpu-transfer-scheduling.md`.

Looking further out, v0.27 adds a **device-placement scheduler** — given a whole graph, it decides which nodes should cook on CPU vs CUDA to minimise total cook + transfer time. This one is **dormant** on the stock node (it needs a standalone host that hands TEX the whole graph); its correctness baseline is the same `auto` rule you already get — "a node runs where its input is, else the default device." Alongside it, the same work laid down a **cancellation and progress** substrate — a cook can bail at its next yield point. As of v0.29 the cancellation half is wired into ComfyUI's **Stop button**: hit Stop and a running TEX node now aborts instead of grinding to the end. As of v0.44, that abort reaches further inside a single cook: a long `gauss_blur` and the mipmap-pyramid builder now check for Stop *between* their internal passes too, instead of only before/after the whole call — so hitting Stop mid-blur on a big frame no longer waits for that blur to finish first, and a cancelled cook now reliably surfaces as a clean stop rather than an error message. The progress sink — and a standalone host abandoning a stale cook the instant a newer edit arrives — still needs a host that passes them in, as does the device-placement scheduler above.

---

## Seeing what's happening

### The performance HUD

Each TEX node shows a little badge after it cooks: which tier actually ran, how long it took, and the precision used. If a fast path *declined* and fell back, the badge goes amber and tells you what bailed — no more guessing why a node feels slow. Hover it for the full reason. It's **on by default**; the toggle lives at **Settings → TEX → "TEX Debug: Per-node tier/timing HUD"** if you'd rather hide it.

### `debug_print` — peek at a value mid-program

```c
float g = luma(@image);
debug_print("luma", g, 0, 0);   // taps the value at pixel (0,0)
@OUT = vec3(g);
```

`debug_print(label, value, x, y)` returns `value` unchanged (so you can drop it inline) and reports what it saw at that pixel in the HUD badge. Handy for "is this number what I think it is?" without wiring a preview.

### `debug_nan_highlight` — find the broken pixels

Flip it on and any pixel that went **NaN or Inf** turns **bright magenta** — an instant visual for a `0/0`, a `log` of a negative, or an fp16 overflow. Pixels where a *guarded* division hit its safety floor (like `1/(x-x)`, which returns 0 instead of NaN) turn **cyan** — a gentler "this went singular here" hint. Off by default and free when off.

### TEX Doctor — what's my environment?

Right-click the node → **TEX Doctor**. A panel opens with the facts: your torch/CUDA version, whether Triton and MSVC are present, cache size, which tier each mode resolves to, and — if your GPU isn't one we've measured — a note that the performance gates were calibrated on a different card (and which one). It's the first thing to check when a compile mode isn't behaving.

---

## Checking your GPU (`tex validate-hw`)

TEX's speed heuristics were measured on the two cards above. Want to know if they hold on *yours*? From the TEX Wrangle folder, with your ComfyUI Python:

```
python -m TEX_Wrangle.tex_cli validate-hw
```

It runs a quick set of measurements on your card — the fp16 crossover, the CUDA-graph gate, TF32, scatter determinism — and writes a shareable report (`benchmarks/results/validate_hw.md`, plus a `.json`). Any lane it can't run (no Triton, pre-Ampere for TF32, CPU-only) skips with a clear reason — it never fails. If you've got an Ampere / Ada / Blackwell card, pasting that report into an issue genuinely helps: it's how a third architecture becomes a *verified* profile instead of falling back to the Turing numbers.

---

## Running TEX without ComfyUI

The compiler and runtime don't actually need ComfyUI — handy for scripting or a quick sanity check. Save a program to a `.tex` file and:

```
python -m TEX_Wrangle.tex_cli run myprogram.tex --in input.png --out output.png
```

Add `--device cuda`, `--precision auto`, or `--compile-mode cuda_graph` just like the node widgets. It reads PNG/JPG (and `.exr` for HDR/scene-linear), and errors come back as one clean line, not a stack trace.

Two other CLI subcommands worth knowing: `tex help <fn>` prints a built-in's signature and example (omit the name to list every function), and `tex build <tool.textool>` validates and type-checks a shared TEX tool.

---

**See also:** [Troubleshooting](Troubleshooting) for specific error messages · [Error Codes](Error-Codes) for the `ENNNN` reference · [Sampling, Noise, and Color](Sampling-Noise-and-Color) for the per-pixel building blocks.
