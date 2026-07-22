# Running TEX Standalone

TEX started life inside a ComfyUI node, but the compiler and the runtime never actually needed ComfyUI. As of v0.22 the cook engine is a plain Python module, and as of v0.28 there's a second host that proves it — a live image viewer that cooks a fused pipeline with **zero** ComfyUI imports.

So you can run a `.tex` program from a shell, script it in Python, or build your own tool around it. Same compiler, same functions, same output.

---

## Why this works

A TEX cook is three pieces: a compiler (lexer → parser → type checker), a tree-walking tensor runtime, and — until v0.22 — a ComfyUI node that glued them together. The gluing was the only ComfyUI-shaped part, and it was doing too much.

v0.22 pulled the cook out into `tex_engine`. Everything that used to be reachable only through the node — tier selection, the interpreter fallbacks, strip tiling, the OOM ladder, the `precision="auto"` gate — now lives in a host-agnostic module. The node became a thin marshal-in → engine → marshal-out wrapper.

**What this teaches:** the ComfyUI node is now just *one* host. When there's no ComfyUI around, the engine's host seam degrades to `NullHostServices` (which still knows how to measure your VRAM), and the cook runs exactly the same.

The proof it works: TEX's own tests pass with `comfy` blocked, and v0.28 shipped an actual second host you can run right now.

---

## The `tex run` CLI

The fastest way to run a program outside ComfyUI. Save a `.tex` file, point it at an image, get an image back:

```
python -m TEX_Wrangle.tex_cli run examples/grayscale.tex --in in.png --out out.png
```

```
tex run: examples/grayscale.tex on in.png -> out.png (cpu/fp32/png/8bit)
```

**What just happened:** the CLI read your program, loaded `in.png`, cooked it through the real engine (`tex_engine.cook` — the same one the node uses), and wrote `out.png`. No ComfyUI node, no schema, no slot protocol was anywhere in the call path.

> The tool's program name is `tex`, so its messages and errors say `tex run: …`. We'll write it that way for short, but the actual command is `python -m TEX_Wrangle.tex_cli run`.

### Flags

Everything you'd set on the node widgets, you set here:

| Flag | Values | Default | What it does |
|------|--------|---------|--------------|
| `--in` | path | *required* | Input image — `png`/`jpg`, or `.exr` |
| `--out` | path | *required* | Output image — `.exr` writes float/half EXR, otherwise PNG |
| `--device` | `cpu` \| `cuda` | `cpu` | Where the cook runs |
| `--precision` | `fp32` \| `auto` \| `fp16` | `fp32` | Compute precision (see [Speed, Precision, and Debugging](Speed-Precision-and-Debugging)) |
| `--compile-mode` | `none` \| `auto` \| `torch_compile` \| `cuda_graph` | `none` | Backend acceleration |
| `--bit-depth` | `8` \| `16` | `8` | PNG bit depth (ignored for `.exr`) |
| `--half` | flag | off | For `.exr` output, store HALF instead of FLOAT |

A couple of real invocations:

```
python -m TEX_Wrangle.tex_cli run vignette.tex --in a.png --out b.png --device cuda --precision auto
python -m TEX_Wrangle.tex_cli run grade.tex   --in a.exr --out b.exr --half
```

**What this teaches:** `--device cuda --precision auto` gives you the same accuracy-safe fp16 gate the node has. And because `.exr` in / `.exr` out cooks under the value-preserving `engine` profile, HDR values (negatives, anything over 1.0) survive the round-trip that a PNG would clamp.

### Errors read like a CLI, not a crash

A bad path, a syntax error, or a failed cook comes back as a clean `tex run: error:` message — never a Python traceback. A missing file is one line:

```
tex run: error: [Errno 2] No such file or directory: 'in.png'
```

A syntax error keeps the compiler's source-caret diagnostic (the same one the node shows you):

```
tex run: error: I didn't expect `}` here.
    |
  2 | }
    | ~
  > Help: A value was expected at this point — a number, variable, @input, or vec(...).
  > Error Code: E2003
```

### Honest limits

- **One input image.** `tex run` binds `--in` to the program's single wire input. A program that wires two distinct inputs (say `@A` and `@B`) is refused with a clear message — multi-input programs still need ComfyUI. (A `--bind NAME=path` option is noted as a future addition, not something that exists today.)
- **torchvision required.** Image I/O is torchvision-only (no numpy, no PIL, on purpose). If it's missing you get a one-line `pip install torchvision` prompt.
- **PNG output is 8-bit RGB.** Alpha is dropped on PNG write (with a note on stderr); reach for `.exr` or `--bit-depth 16` when you need more.
- **EXR ingest is RGB/RGBA only.** A depth/AOV/multi-plane EXR is refused rather than silently reinterpreted — named planes are a future host feature.

The [Speed, Precision, and Debugging](Speed-Precision-and-Debugging) page has a shorter version of this CLI section; this is the fuller story, and the two agree.

### The other subcommands

`run` isn't the only thing the CLI does. Same entry point, no ComfyUI:

```
python -m TEX_Wrangle.tex_cli help                # list every built-in function, by category
python -m TEX_Wrangle.tex_cli help smoothstep     # signature + description + example for one
python -m TEX_Wrangle.tex_cli validate-hw         # measure whether TEX's perf gates hold on YOUR GPU
python -m TEX_Wrangle.tex_cli build tool.textool  # validate + type-check a .textool tool manifest
```

`tex help` reads the stdlib registry directly — it's the same source the [Function Reference](Function-Reference) is generated from, so it can't drift. `tex validate-hw` is worth running once on a new machine to see if the shipped speed assumptions actually hold on your card.

---

## Scripting it in Python

If you're building something around TEX, skip the CLI and call the engine directly. The one-shot entry point is `tex_engine.cook`:

```python
from TEX_Wrangle import tex_engine

res = tex_engine.cook(
    "@OUT = vec4(@A.rgb * 1.2, 1.0);",
    {"A": img},                 # img is a [B, H, W, C] float tensor
    device_mode="cuda",
)
out = res.outputs["OUT"]        # raw [B, H, W, 4], unclamped fp32
```

**What just happened:** you handed the engine a program and a dict of bindings, and got back a `CookResult`. Its `.outputs` are keyed by the `@name`s you assigned in the program. Note *raw* — the engine returns unclamped tensors and leaves conversion to you (that's the `engine` egress profile; the node applies the `comfy` profile to clamp and drop alpha for display).

`cook` accepts the same keywords the CLI exposes: `device_mode`, `precision`, `compile_mode`. That's the whole surface for a simple host — one function, tensors in, tensors out.

---

## The standalone host demo

The real proof lives in `examples/host_demo.py`: a ~250-line image viewer that cooks a fused **grade → blur → vignette** pipeline and lets you scrub a slider live. It imports `torch`, the TEX package, and the Python standard library — and nothing else. No `comfy`, no node, no JS extension.

Run it:

```
python examples/host_demo.py
```

Then open **http://127.0.0.1:8760** and drag the *vignette strength* slider. Each drag cooks a new frame; the readout under the canvas shows the cook time and whether it was a cache hit.

Or just run the benchmark and exit:

```
python examples/host_demo.py --bench
```

```
PM-2 benchmark: 4.12 ms/frame warm at 1024^2 on cuda (<50 ms target: PASS)
```

**What this teaches** — the demo is small, but it exercises the whole engine-as-a-host story:

| Piece | What the demo does with it |
|-------|----------------------------|
| **Fused cook** | Builds the three stages as a GraphSpec and cooks them fused in one call (`tex_engine.cook(..., chain_payload=spec)`) — the same fusion the node's [TEX Fusion](TEX-Fusion) uses, driven by a non-ComfyUI host. |
| **Frame cache** | Arms its *own* `ResultCache`. Scrub back to a strength you already visited and the frame is a cache hit — no recook. |
| **Cancellation** | Every cook takes a cancel token; a fresh slider drag supersedes the in-flight cook so you never wait on frames nobody will see. |
| **Engine session** | Holds all of it through one `EngineSession` (below). |
| **Raw values** | Switches to the `engine` egress profile so the cook hands back raw fp32. |

The three stages are ordinary TEX — the interesting part is that a host assembled and cooked them itself. The vignette terminal, for instance, is just:

```c
float d = distance(vec2(u, v), vec2(0.5, 0.5));
float vig = 1.0 - $strength * smoothstep(0.15, 0.75, d);
@OUT = vec4(@IN.rgb * vig, 1.0);
```

(The demo uses `@IN` as the chain-carrying binding and a procedural test image, so it doesn't even need a file on disk to show you something.)

One honest caveat, straight from the demo's own comments: the browser is only the *display* surface — the RGBA blit to a `<canvas>` is deliberately kept out of the measured cook budget. The Windows embedded Python ships no tkinter, so a tiny `http.server` stands in for a native window. The engine-side cook is what the PM-2 benchmark measures, and that's what stays under 50 ms/frame warm at 1024².

---

## The engine session

A long-running host — a compositor open for days, or the demo above — wants *one* handle to hold and reset the engine's state, not six imports. That handle is `EngineSession` (`tex_session.py`).

The engine's cook state actually lives in a few module-level singletons: the program/compile cache, the VRAM cache governor, the host services, and a per-thread interpreter pool. `EngineSession` names all of that behind one object:

```python
from TEX_Wrangle import tex_api
from TEX_Wrangle.tex_runtime.host import NullHostServices

session = tex_api.default_session()
session.set_host(NullHostServices())   # no ComfyUI, but still VRAM-aware

# ... cook many frames ...

print(session.stats())                 # per-pool cache bytes
session.reset()                        # shed in-memory tensor caches between projects
session.close()                        # reset + drop host services at exit
```

**What this teaches:** you get a single lifecycle surface — `reset()`, `close()`, `stats()` — over state that otherwise lives in six places. `reset()` sheds the in-memory tensor caches (the thing a days-long process needs to drop between projects); the program/codegen *disk* caches persist, which is the whole point of a warm relaunch.

Two honest notes, because the source is honest about them:

- **Phase 1 is one session.** Today there's exactly one session — the process default — and its caches *are* the module singletons (views, not copies). That's deliberate: it means ComfyUI is byte-identical whether or not a session handle exists. A second, fully isolated session that owns its own caches is a later phase.
- **No lock.** A session doesn't add thread-safety; it *names* the single-cook-thread boundary. `reset()` is safe on the one cook thread and unsafe to call mid-cook — same as it always was.

---

## Where to go next

You now have three ways to run TEX without ComfyUI: the `tex run` CLI for one-off files, `tex_engine.cook` for scripting, and the session handle when you're building something that runs for a while. The host demo source (`examples/host_demo.py`) is the best worked example of all three together — read it, then run it.

**See also:** [Speed, Precision, and Debugging](Speed-Precision-and-Debugging) for what `--precision` and `--compile-mode` actually do · [TEX Fusion](TEX-Fusion) for the fused-chain cook the demo drives · [Function Reference](Function-Reference) for everything `tex help` lists · [Home](Home) for the big picture.
