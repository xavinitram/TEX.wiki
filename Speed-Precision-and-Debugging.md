# Speed, Precision, and Debugging

Your code is only half the node. The other half is a handful of small controls that decide **where** it runs, **how fast**, at **what precision**, and how you **see what it's doing**. You can ignore all of them and TEX just works — but when you want more speed or you're chasing a weird result, this is the page.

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

- **`cuda_graph`** — the big one for small programs on a GPU. It records the whole cook as a CUDA graph and replays it, skipping per-kernel launch overhead. Great for lots of little operations at moderate resolution; it needs a GPU but **no extra install**. It quietly bows out (falls back to the normal path) when it wouldn't help, so it's safe to leave on.
- **`torch_compile` / `auto`** — JIT-compiles through TorchInductor. These give a GPU speedup **only if Triton is installed**, which it usually isn't on Windows. Without it, they fall back to the interpreter on CUDA (no harm, no gain). On CPU it works but the first compile is slow and often isn't worth it for small programs. `auto` trials it in the background and only commits on a *measured* win.

Not sure what your machine can actually do? Run **`tex doctor`** (below) — it tells you whether Triton and a C++ compiler are present, and which mode each setting will really use.

### Precision: `fp32` vs `auto` vs `fp16`

- **`fp32`** (default) — full precision. Always correct. Start here.
- **`auto`** — *experimental, accuracy-safe.* TEX runs a quick condition-number check on your program and only uses fp16 where it can prove the result stays accurate (smooth pointwise math, CUDA, ≥1024×1024). Everything risky stays fp32, and a per-cook safety net re-runs in fp32 if anything slips through. Think of it as a **convenience that never hurts accuracy** rather than a guaranteed speedup.
- **`fp16`** — *expert.* Forces half precision everywhere for the raw ~1.3–1.5× win, with **no safety net**. Coordinates and sampling stay fp32, but threshold/branch/amplifying programs can diverge or go NaN. Use only when you know your program is smooth and you've checked the output.

---

## Seeing what's happening

### The performance HUD

Turn on **Settings → TEX → Debug → perfHud**. Now each TEX node shows a little badge after it cooks: which tier actually ran, how long it took, and the precision used. If a fast path *declined* and fell back, the badge goes amber and tells you what bailed — no more guessing why a node feels slow. Hover it for the full reason.

### `debug_print` — peek at a value mid-program

```c
float g = luma(@image);
debug_print("luma", g, 0, 0);   // taps the value at pixel (0,0)
@OUT = vec3(g);
```

`debug_print(label, value, x, y)` returns `value` unchanged (so you can drop it inline) and reports what it saw at that pixel in the HUD badge. Handy for "is this number what I think it is?" without wiring a preview.

### `debug_nan_highlight` — find the broken pixels

Flip it on and any pixel that went **NaN or Inf** turns **bright magenta** — an instant visual for a `0/0`, a `log` of a negative, or an fp16 overflow. Pixels where a *guarded* division hit its safety floor (like `1/(x-x)`, which returns 0 instead of NaN) turn **cyan** — a gentler "this went singular here" hint. Off by default and free when off.

### `tex doctor` — what's my environment?

Right-click the node → **TEX Doctor**. A panel opens with the facts: your torch/CUDA version, whether Triton and MSVC are present, cache size, which tier each mode resolves to, and — if your GPU isn't one we've measured — a note that the performance gates were tuned on a different card. It's the first thing to check when a compile mode isn't behaving.

---

## Checking your GPU (`tex validate-hw`)

TEX's speed heuristics (when the CUDA-graph path wins, when fp16 starts paying off) were calibrated on one specific GPU. Want to know if they hold on *yours*? From the TEX Wrangle folder, with your ComfyUI Python:

```
python -m TEX_Wrangle.tex_cli validate-hw
```

It runs a quick set of measurements on your card and writes a shareable report (`benchmarks/results/validate_hw.md`). Any lane it can't run (no Triton, pre-Ampere for TF32, CPU-only) skips with a clear reason — it never fails. If you've got an Ampere / Ada / Blackwell card, pasting that report into an issue genuinely helps tune TEX for everyone.

---

## Running TEX without ComfyUI

The compiler and runtime don't actually need ComfyUI — handy for scripting or a quick sanity check. Save a program to a `.tex` file and:

```
python -m TEX_Wrangle.tex_cli run myprogram.tex --in input.png --out output.png
```

Add `--device cuda`, `--precision auto`, or `--compile-mode cuda_graph` just like the node widgets. Errors come back as one clean line, not a stack trace.

---

**See also:** [Troubleshooting](Troubleshooting) for specific error messages · [Error Codes](Error-Codes) for the `ENNNN` reference · [Sampling, Noise, and Color](Sampling-Noise-and-Color) for the per-pixel building blocks.
