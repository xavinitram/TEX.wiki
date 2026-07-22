# Interactive Cooking

Interaction feels instant when the tool does *less* work per frame. Drag a slider, scrub a playhead, pan a viewport — the honest goal is to recook only what actually changed, and to remember what you already cooked.

This page is about the two machinery pieces TEX built for exactly that: **spatial laziness** (v0.24 — "see less, cook less") and the **frame cache** (v0.25 — "remember frames"). Both are real, shipped, measured, and tested. Both are also, right now, **engine-host features rather than ComfyUI-node features** — and this page is honest about that line the whole way through. If you just want a fast ComfyUI node today, the good news is the [two-tier program cache](Speed-Precision-and-Debugging) and [TEX Fusion](TEX-Fusion) already give you that; this page is the layer underneath, for when TEX drives a live viewport.

---

## The problem: a scrub recooks everything

Picture a compositor. You have a grade, a blur, a vignette. You nudge the blur radius by one pixel. What recooks?

Naively: the whole frame. Every pixel, every op, top to bottom — even the corner pixels the blur nudge can't possibly reach, even the frame you cooked two seconds ago and will cook again identically two seconds from now.

That is the interactivity tax, and it has two halves:

| Half of the tax | The fix | Release |
|-----------------|---------|---------|
| You cook pixels the edit can't affect | **Spatial laziness / ROI** — cook only the region the viewer asks for | v0.24 |
| You recook a frame you already cooked | **The frame cache** — remember a cooked frame, keyed by identity | v0.25 |

The rest of this page walks both.

---

## Part 1 — See less, cook less (spatial laziness)

The single biggest lever a compositor has is to **cook only the pixels the viewer asks for**. If your viewport shows a 512×512 crop of a 4K plate, cooking the other 15/16ths is pure waste. If a slider only touches a mask in one corner, the other three corners are already correct.

TEX was unusually close to this already: the memory tiler cooks tall images in horizontal strips with *seam-exact* coordinates (a strip's `iy`, `v`, `ih` match the untiled cook exactly). v0.24 generalizes that from a 1-D strip to a 2-D window — and, on the batch axis, a temporal window.

### Step 1 — TEX knows how far each pixel reaches

Before it can cook a sub-region, TEX has to know how far out each pixel reads. That's the **footprint analysis** (`tex_roi.py`), and it sorts every input binding onto a three-rung ladder:

```
point  ⊑  halo(up, down, left, right)  ⊑  image
```

- **`point`** — the output pixel reads only the *same* input pixel. Pure per-pixel work: a grade, a blend, a curve.
- **`halo(u,d,l,r)`** — the output pixel reads a bounded neighbourhood. A blur, an erode, a dilate.
- **`image`** — the output pixel could read *anywhere*: a `sample()` with a computed coordinate, a whole-image reduction. The top of the ladder, and the point where laziness gives up.

You can see it yourself. This is the real analysis, callable standalone:

```python
from TEX_Wrangle import tex_roi

tex_roi.binding_footprints("@OUT = @A * 1.2;")
# {'A': Footprint(kind='point', ...)}

tex_roi.binding_footprints("@OUT = gauss_blur(@A, 2.0);")
# {'A': Footprint(kind='halo', up=6, down=6, left=6, right=6, ...)}
```

**What just happened:** a pure multiply reports `point` — every output pixel needs exactly one input pixel. A `gauss_blur(@A, 2.0)` reports a **±6** halo, not ±2.

### The ±6 that isn't ±2 (the trap that keeps ROI correct)

That `6` is the whole ballgame. `gauss_blur`'s second argument is `sigma`, not a pixel radius — the kernel actually reaches `ceil(3·sigma)` pixels. A `sigma` of 2.0 reads **±6 px**.

If the analysis had trusted the argument as a pixel count, it would pad every ROI seam by 3× too little and produce silently wrong pixels at every tile boundary — the worst failure a compositor can ship. So each halo function carries its own **reach multiplier** in the registry (`gauss_blur` is `×3.0`; `erode`/`dilate` are `×1.0` because their radius really is pixels). A test cooks a one-pixel impulse through each function and asserts the measured spread never exceeds the declared reach, so a wrong multiplier fails loudly in CI rather than quietly at a seam.

**What this teaches:** laziness is only worth anything if it's *exactly* correct. TEX spends most of its ROI effort on that word "exactly."

### Step 2 — the `roi=` window: narrow, cook, crop

Given the footprints, cooking a sub-region is one clean model. For an output window `[x0, x0+w) × [y0, y0+h)` of a full `W×H` image:

> **Cook region = ROI ⊕ H**, where `H` is the program's single largest halo reach. Narrow *every* spatial input uniformly to that region, cook at the cook-region grid with seam-exact coordinates, then **crop** each output back to the ROI.

Everything in the cook shares one grid, so pointwise reads, the blur/morphology ops, and the coordinate built-ins (`ix`, `iy`, `u`, `v`) all line up by construction. Why it's correct:

- **Pointwise** (`H = 0`): the narrowed input and the coordinate grid share the ROI shape — **bit-exact**, identical to the strip tiler in 2-D.
- **A blur/morphology op** on the `ROI ⊕ H` input: every ROI-interior pixel sits `H` pixels from the narrowed edge, so its window reads the *same real neighbours* as the full cook. Integer morphology (`erode`/`dilate`) is **bit-exact**; convolution and bilateral match to about **1 ulp** (`torch` picks different SIMD blocking for a small tile than a full frame, so the last bit of an `exp`/weighted sum can wander — measured peak `1.8e-7`, far below the 8-bit quantum of `3.9e-3`, invisible in a viewport).

The `roi_plan()` call tells you whether a program can do this and how wide its halo is:

```python
tex_roi.roi_plan("@OUT = @A * 1.2;")
# RoiPlan(executable=True, halo=0, narrow={'A'})

tex_roi.roi_plan("@OUT = gauss_blur(@A, 2.0);")
# RoiPlan(executable=True, halo=6, narrow={'A'})

tex_roi.roi_plan("@OUT = sample(@A, u + 0.1, v);")
# RoiPlan(executable=False, ...)   ← a gather; cook whole-frame
```

**What just happened:** the grade and the blur are ROI-executable (cook a window, save the rest). The `sample()` — an unbounded gather — falls back to a whole-frame cook. That fallback is the safe default everywhere: **anything the analysis can't ground → whole image**. A too-large cook is a missed optimisation; a too-small one is a wrong pixel, and TEX never ships that.

The ops that *do* narrow are exactly the dominant compositing ones — grade, blur, vignette, mask shrink/grow:

```c
// All ROI-executable — a slider scrub can recook just the visible window
f$sigma = 2.0;
@OUT = gauss_blur(@A, $sigma);
```

```c
// Mask shrink — integer morphology, bit-exact under ROI
f$radius = 3.0;
@OUT = erode(@A, $radius);
```

### The differential oracle (the reason you can trust it)

None of this ships on trust. The ROI executor is gated behind a **differential fuzz oracle**: a seeded generator emits random ROI-executable programs, cooks each over a set of random sub-windows tiling the frame, reassembles the full frame from the pieces, and asserts it matches the plain whole-frame cook to `maxdiff < 1e-5`. Pointwise and morphology land bit-exact; conv/bilateral land within that ~1-ulp envelope. Add the reach-pinning impulse test and a set of "never-sever" rows (a gather or a scatter must fall back, never shrink), and the flag can't flip until that whole lane is green.

### The temporal twin (video, on the batch axis)

The same idea rotates 90° onto the batch axis. `frame_window()` computes how many frames forward and back a program reads; `batch_sliceable()` says whether the batch can be cooked in frame-strips to bound VRAM on a long video:

```python
tex_roi.batch_sliceable("@OUT = @A * 1.2;")     # True  — per-frame, strip freely
tex_roi.frame_window("@OUT = @A * 1.2;")        # (0, 0) — reads only the current frame
```

Any *cross-frame* read (`fetch_frame`, `sample_frame`, or the `@A[ix,iy,frame]` sugar) is an absolute index into the batch, which a strip would clamp to the wrong (frozen) frame — so any frame op forces a whole-batch cook, the temporal analog of a spatial gather. Pointwise-over-batch programs (which may still blur *within* each frame) strip safely. See [Batch and Temporal Processing](Batch-and-Temporal-Processing) for the frame ops themselves.

### Honest scope — where ROI is today

This is the part to read twice.

> **ROI sub-region execution ships flagged OFF.** No ComfyUI cook passes `roi=`. The auto-narrow path engages only when the env var `TEX_ROI_EXEC=1` is set *and* a host actually asks for a sub-region — and only on the interpreter tier (the compiled/graph tiers don't thread `roi=`, so they cook whole-frame, same as tiling). The footprint **analysis** (`binding_footprints`, `roi_plan`, `frame_window`) is always available as substrate; the **execution** is dormant until a viewport host consumes it.

So today, in a normal ComfyUI graph, ROI changes nothing — every cook is whole-frame, exactly as before. What v0.24 shipped is the *correct, tested substrate* a live viewport turns on. The flag flips to a real path when the fuzz lane stays green across nightly runs and a host (a standalone viewport) exists to ask for a window.

---

## Part 2 — Remember frames (the frame cache)

The second half of the tax is recooking a frame you already cooked. TEX has always persisted *programs* beautifully — compiled ASTs, codegen sidecars, tier verdicts, all surviving restarts. It persisted *results* not at all. v0.25 builds that half.

### A cooked frame gets an identity, not a fingerprint

To reuse a frame safely you need to answer "is this the same cook?" without re-hashing a megabyte of pixels (and without the collision class that sampling-hash shortcuts carry). The answer is a **lineage key** (`tex_results.lineage_key`) — Nuke's op-hash, composed from *how the frame was made*:

```
lineage_key = H(program_fp × params × upstream_keys × frame
                × device × precision × env_epoch × flags × canvas/ROI)
```

Two details earn their keep:

- **`device` and `precision` are mandatory** — passing `None` for either raises, they're never wildcards. Because a CPU cook and a GPU cook of the same program can differ by up to `6.1e-2`, a cross-device or cross-precision result must mint a *new* key and recook, never serve a stale hit. If the fp16 finiteness net re-cooks a frame in fp32, the key says fp32, matching the actual pixels.
- **No pixels are hashed.** A tensor input enters the key by its *upstream lineage key*, not its content. `env_epoch` (torch version + GPU name + compute capability + the code epoch) means a frame spilled to disk is never served after a torch, driver, GPU, or TEX-code change that would no longer reproduce it.

### The cache itself: RAM tier, disk spill, copy-on-read

`ResultCache` (in `tex_results.py`) is a keyed store of cooked frames:

- **RAM tier** — a byte-budgeted LRU (`TEX_RESULTS_BUDGET_MB`, a conservative default slice of VRAM), kept separate from the stdlib tensor budget so a mip pyramid and a held frame don't evict each other.
- **Disk spill** — when RAM is full, the LRU victim is staged to host, atomically pickled under a `results/` dir (filename = the lineage key), and restored on demand (page-locked on the way back in, so the H2D copy can ride the DMA engine).
- **Copy-on-read** — this one's subtle and load-bearing. A cached frame is stored *frozen*. But on torch 2.12 a frozen (inference) tensor isn't actually write-proof: an in-place op *lands* the write and *then* raises, so the raise is a tripwire, not a rollback. So `get()` hands back an **owned copy by default** — a consumer's `frame.clamp_(...)` can never reach the stored master. `get(key, copy=False)` is the opt-in zero-copy path for a reader that promises not to mutate.

Like ROI, this is gated by a differential oracle: a served frame must equal a freshly cooked one bit-exact, a spill→restore round-trip must be bit-exact, eviction must stay under budget, and a canvas/ROI change must miss.

### First scrub after a relaunch shouldn't jank (prewarm)

CUDA graphs and `torch.compile` artifacts can't be serialized — but the *decisions* about them can. `warm_state.json` persists the graph-capturability verdict (version-tagged by GPU identity, so another card's verdict is ignored), so a relaunch skips re-walking the capture gate instead of re-trialling every program cold.

`tex_api.prewarm` drives that on project load or idle time:

```python
from TEX_Wrangle import tex_api
from TEX_Wrangle.tex_compiler.type_checker import TEXType

programs = [("@OUT = gauss_blur(@A, 2.0);", {"A": TEXType.VEC3, "OUT": TEXType.VEC4})]
tex_api.prewarm(programs, device="cuda")
# returns a summary dict:
# {'programs', 'codegen', 'bg_compile', 'capturable', 'errors'}
```

**What this teaches:** per program, `prewarm` writes the codegen sidecar, submits a background compile (only with VRAM headroom to spare, never mid-capture), and seeds the capturability verdict — so the *first* scrub after a relaunch replays instead of stalling.

### The one thing here that helps every ComfyUI user

Buried in v0.25 is a change that isn't dormant at all. TEX used to version every cached artifact with a single mono-hash over a dozen compiler files — so a comment-only edit to the standard library cold-started *everything*: the parsed programs, the codegen, the tier verdicts, for every user, on every monthly update.

v0.25 splits that into **layered epochs**:

```
AST_EPOCH      → gates the parsed-program cache (.pkl)
CODEGEN_EPOCH  → gates the codegen sidecars (.cg) + the compile dir   (nests AST_EPOCH)
VERDICT_EPOCH  → gates the tier verdicts + warm state                  (nests CODEGEN_EPOCH)
```

**What just happened:** a codegen-only edit now bumps `CODEGEN_EPOCH` but leaves `AST_EPOCH` untouched — so the parse/typecheck/optimize work in the `.pkl` tier **survives** instead of being thrown away. This is transparent and automatic; you just get fewer cold starts after a TEX update. (It's a one-time cache reset at the v0.25 upgrade, then every later codegen edit spares the program cache.)

### Honest scope — where the frame cache is today

Same honesty as ROI:

> **The frame cache is armed by an engine host, not by the ComfyUI node.** ComfyUI already caches node outputs, so wiring a second frame cache under it would only double the memory for no benefit. `ResultCache` ships measured, tested, and **dormant** — the node calls neither `get()` nor `put()`. An engine host (a standalone viewport) arms it. `prewarm` and the layered-epoch invalidation are the parts you can actually feel today.

---

## Automatic vs. opt-in, at a glance

| Mechanism | State today | Who turns it on |
|-----------|-------------|-----------------|
| Footprint analysis (`tex_roi`) | Always available | Substrate — call it directly |
| ROI sub-region execution | Dormant, flagged off | `TEX_ROI_EXEC=1` + a host that passes `roi=` (interpreter tier) |
| Batch/frame striping | Substrate shipped | An engine host that drives `run_batch_strips` |
| Frame cache (`ResultCache`) | Dormant under ComfyUI | Armed by an engine host |
| `prewarm` warm-state | Opt-in helper | Call `tex_api.prewarm(...)` on load/idle |
| Layered cache epochs | **Automatic, everyone** | Nothing — you just get fewer cold starts |
| Program cache + Fusion | **Automatic, everyone** | See [Speed & Debugging](Speed-Precision-and-Debugging) / [TEX Fusion](TEX-Fusion) |

The pattern is deliberate: TEX builds the interactive machinery, proves it exactly correct against a differential oracle, and leaves the *execution* dormant until a real host asks — because doubling a cache under ComfyUI's own cache, or narrowing a cook no viewport requested, is cost with no payoff. Whole-frame is the honest default; the laziness waits for a consumer.

---

## Where this is heading

The gate for both features flipping "on" is the same shape: a host that owns its downstream consumers and has a demand signal a plain node graph can't answer more cheaply — a live viewport that pans and scrubs. When that host exists, the footprint analysis narrows its cooks and the frame cache remembers its frames, and a slider drag recooks a window instead of a frame. Until then, the substrate sits tested and ready.

---

## What's next

- **Program-level speed you have today:** [Speed, Precision, and Debugging](Speed-Precision-and-Debugging)
- **Cooking chained TEX nodes as one:** [TEX Fusion](TEX-Fusion)
- **Video and the frame ops ROI's temporal twin builds on:** [Batch and Temporal Processing](Batch-and-Temporal-Processing)
- **Design notes (the full derivation):** `docs/roi-spatial-laziness.md` and `docs/results-caching.md` in the repo
