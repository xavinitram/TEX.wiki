# Tools — bundle your TEX into a shareable gizmo

You wrote a nice grade in a TEX node. It has six sliders, it does exactly what you want, and now you want to *use it again* — in another graph, next week, on a friend's machine — without copy-pasting code and rewiring widgets.

That's what a **tool** is. It's the compositor's gizmo / macro / Houdini HDA: a named, self-contained bundle of TEX code with a UI, saved as a single `.textool` file. Share the file, and the whole thing — code, sockets, sliders, defaults — travels with it.

```
Grade v1.0.0  [single-stage, filter]
  inputs: image
  params: blackpoint, whitepoint, black, white, multiply, offset, gamma, saturation, mix
  preflight: OK
```

That one file is a working color grade. No dependencies, no external names to resolve, no "install these three other nodes first."

---

## Why you'd make one

- **Reuse.** Freeze a program you like into a named thing with a clean widget panel.
- **Share.** One plaintext file, no repo, no Python. Hand it to someone and they run it.
- **Speed.** A fused tool has a fixed shape, so it can be warm-compiled once (more below).
- **Curation.** Ship a small library of house looks that all behave the same way.

TEX itself dogfoods this: four stock nodes — Grade, Blur, Merge, Vignette — ship *as* `.textool` files, not as hand-written Python. If a stock node can be expressed in TEX, it is one.

---

## The stock tools that ship

Open `stock/` in the TEX Wrangle folder and you'll find five real, reviewed exemplars. Read them — they're the best documentation for the format.

| Tool | Shape | Category | What it does |
|------|-------|----------|--------------|
| **Grade** | single-stage | Color | Nuke-style lift / gamma / gain / offset / saturation |
| **Blur** | single-stage | Filter | Separable Gaussian (`gauss_blur`, radius ≈ 3·sigma px) |
| **Merge** | single-stage | Compositing | Blend `@A`/`@B` with 10 modes (add, screen, overlay, soft-light, …) |
| **Vignette** | single-stage | Effects | Soft radial edge-darken — outputs an image **and** a mask |
| **GradeVignette** | **fused** | Look | Grade feeding a vignette, compiled into one block |

Merge is the interesting one: it reads *two* image inputs (`@A`, `@B`). Vignette is the other: it produces *two* outputs. Neither needs anything fancy — a tool exposes whatever sockets and widgets its code declares.

---

## Anatomy of a `.textool`

A `.textool` is UTF-8 JSON with three parts: a **manifest** (who am I), the **code** (what I do), and **promoted params** (my UI). Here's the whole Blur tool, unabridged:

```json
{
  "manifest_schema": 1,
  "name": "Blur",
  "tool_version": "1.0.0",
  "tex_language": "0.25",
  "min_engine": "0.26.0",
  "category": "Filter",
  "context": "filter",
  "author": "TEX",
  "doc": "Separable Gaussian blur (radius ~= 3*sigma pixels).",
  "code": "// Blur — separable Gaussian (stdlib gauss_blur, radius ~= 3*sigma px).\nf$sigma = 2.0;\n@OUT = gauss_blur(@image, $sigma);\n",
  "inputs": [{ "name": "image", "type": "IMAGE" }],
  "outputs": [{ "name": "OUT", "type": "IMAGE" }],
  "promoted_params": [
    { "name": "sigma", "internal": "sigma", "stage": null, "type": "f",
      "default": 2.0, "metadata": { "min": 0.0, "max": 50.0, "label": "Sigma", "step": 0.1 } }
  ]
}
```

**What just happened:** the entire tool is two lines of TEX plus a widget description. The `code` field is your program, exactly as you'd type it into a node. `inputs`/`outputs` are the sockets a host wires. `promoted_params` is the slider panel.

Here's what each manifest field means:

| Field | Meaning |
|-------|---------|
| `manifest_schema` | Format version. Today it's `1`. A newer manifest is *rejected*, never mis-read. |
| `name` | Display / node name. **Required.** |
| `tool_version` | Your version of the tool (semver string). |
| `tex_language` | The TEX language version the code was written against (advisory). |
| `min_engine` | Minimum TEX package version. Fails at **install**, not at cook. |
| `category` | Palette grouping (`Color`, `Filter`, …). |
| `context` | Where a host surfaces it: `generator`, `filter`, `transition`, or `keyer`. |
| `doc`, `author` | Free text. |
| `inputs` | External `@` bindings — `[{name, type}]`, type is `IMAGE`/`MASK`/`LATENT`. |
| `outputs` | Output ports a host wires — `[{name, type}]`. |
| `promoted_params` | The widgets (below). |
| `code` **or** `graphspec`+`terminal_code` | The program. Exactly one form. |

### Promoted params are your UI

A promoted param is one widget. It maps an external name onto a `$param` inside your code:

```json
{ "name": "sigma", "internal": "sigma", "stage": null, "type": "f",
  "default": 2.0, "metadata": { "min": 0.0, "max": 50.0, "label": "Sigma", "step": 0.1 } }
```

- `name` — the widget label the user sees / a host wires.
- `internal` — the `$param` name inside the stage's code (`$sigma` here).
- `stage` — `null` for a single-stage tool; for fused tools, the stage index or `"terminal"`.
- `type` — a LANG-1 type hint: `f` (float), `i` (int), `s` (string), `b` (bool), `c`/`v2`/`v3`/`v4` (color/vectors).
- `default` — the value used when nothing is passed.
- `metadata` — recognised keys are `min`, `max`, `step`, `precision`, and `label`. Nothing else.

**What this teaches:** the widget is just a described `$param`. When you write `f$sigma = 2.0;` in a node and publish it, that FLOAT slider — its min, max, step, label — becomes a promoted param. Instancing the tool later rebuilds the exact same widget you started with. See [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters) for how `$` widgets work in the first place.

---

## Single-stage vs fused

There are two shapes, both `.textool`:

**Single-stage** — one TEX program with promoted params. All four stock tools are this shape. It can still read several inputs (Merge reads `@A` and `@B`) and write several outputs (Vignette writes `darkened` and `vignette_mask`). It cooks as a plain program. This is the shape you'll make 95% of the time.

**Fused (multi-stage)** — a chain of stages compiled into one block, with **exactly one** external image source. This is the same fusion machinery that collapses a chain of wired TEX nodes into a single cook (see [TEX Fusion](TEX-Fusion)) — a tool just bottles it.

Here's Vignette, a single-stage tool with two outputs:

```c
f$strength = 1.0;
float cx = u - 0.5;
float cy = v - 0.5;
float dist = hypot(cx, cy);
float falloff = 1.0 - smoothstep(0.3, 0.7, dist * $strength);
@darkened = @image * falloff;
m@vignette_mask = falloff;
```

**What just happened:** one input (`@image`), one slider (`$strength`), two outputs. The `m@` prefix marks `vignette_mask` as a MASK output. That's the entire tool — the manifest just wraps this in JSON and lists the two output ports.

---

## How a fused tool works

GradeVignette chains a grade into a vignette. Instead of one big program, it stores each **stage** separately plus a **terminal** stage, and the engine splices them into a single compiled block at cook time.

The upstream stage (a gain/gamma grade):

```c
f$gain = 1.0;
f$gamma = 1.0;
vec3 c = @image * $gain;
float ex = 1.0 / max($gamma, 0.0001);
@OUT = vec3(spow(c.r, ex), spow(c.g, ex), spow(c.b, ex));
```

The terminal stage (the vignette that finishes the chain):

```c
f$strength = 1.0;
float cx = u - 0.5;
float cy = v - 0.5;
float falloff = 1.0 - smoothstep(0.3, 0.7, hypot(cx, cy) * $strength);
@OUT = @image * falloff;
```

The manifest wires them together with a `graphspec` (the stage chain) and a `terminal_code` (the last stage). Each promoted param declares which stage it targets:

```json
"promoted_params": [
  { "name": "gain",     "internal": "gain",     "stage": 0,          "type": "f", "default": 1.0, "metadata": { "min": 0.0, "max": 4.0, "label": "Gain" } },
  { "name": "gamma",    "internal": "gamma",    "stage": 0,          "type": "f", "default": 1.0, "metadata": { "min": 0.01, "max": 4.0, "label": "Gamma" } },
  { "name": "strength", "internal": "strength", "stage": "terminal", "type": "f", "default": 1.0, "metadata": { "min": 0.0, "max": 2.0, "label": "Vignette" } }
]
```

**What this teaches:** `stage: 0` sends the value into the grade; `stage: "terminal"` sends it into the vignette. The user sees one panel with three sliders — Gain, Gamma, Vignette — and never knows there were two stages. And because the fused path *is* the same path a collapsed node chain takes, a fused tool cooks **bit-identical** to the two nodes wired up by hand. That equivalence is the release's exit gate, checked on CPU and CUDA.

A few honest constraints on fused tools:

- **Exactly one external image source.** Multi-input blends (like Merge) are *single-stage* tools, not fused chains.
- **It fuses or it's rejected.** There's no sequential fallback — an unfusable multi-stage tool is a build error, caught before it ships.
- **No tool-nesting.** A tool's stages are all inline; a tool can't reference another tool by name. Everything is in the one file.

---

## Building one with `tex build`

`tex build` validates a `.textool`, type-checks its code, and reports what it found — without cooking anything. It's how you check a tool before you ship it, and it exits non-zero on an error so you can gate CI with it.

```
python -m TEX_Wrangle.tex_cli build stock/grade.textool
```

```
Grade v1.0.0  [single-stage, filter]
  language: 0.25   min-engine: 0.26.0
  inputs: image
  params: blackpoint, whitepoint, black, white, multiply, offset, gamma, saturation, mix
  preflight: OK
```

Point it at a fused tool and it says so:

```
python -m TEX_Wrangle.tex_cli build stock/grade_vignette.textool
```

```
GradeVignette v1.0.0  [fused, filter]
  language: 0.25   min-engine: 0.26.0
  inputs: image
  params: gain, gamma, strength
  preflight: OK
```

The flags:

| Flag | Effect |
|------|--------|
| *(none)* | Validate + type-check + print a human report. Exits non-zero on a preflight error. |
| `--json` | Emit the report as JSON (for CI / tooling). |
| `--emit PATH` | Write a normalized/refreshed manifest to `PATH`. |
| `--warm` | Also warm-compile the tool at its param signature. **Off by default** — see the safety note. |

The `--json` report is machine-readable:

```
python -m TEX_Wrangle.tex_cli build stock/blur.textool --json
```

```json
{
  "name": "Blur",
  "tool_version": "1.0.0",
  "tex_language": "0.25",
  "min_engine": "0.26.0",
  "category": "Filter",
  "context": "filter",
  "shape": "single-stage",
  "inputs": [
    { "name": "image", "type": "IMAGE" }
  ],
  "promoted_params": ["sigma"],
  "warnings": [],
  "ok": true,
  "diagnostics": [],
  "output_warnings": []
}
```

**What just happened:** `build` ran the tool's code through the type checker — the same check the node editor gives you — and confirmed the manifest is well-formed. It compiled *no* generated code. `ok: true` means the tool would cook; a type error would show up in `diagnostics` and flip the exit code.

> **Note on the command name.** The runner is invoked as `python -m TEX_Wrangle.tex_cli build …`. Its program name is `tex`, so the rest of this page writes it as `tex build` for short — the two are the same thing.

---

## Publishing and sharing

The everyday way to *make* a tool is from inside ComfyUI: a **"Publish as TEX tool…"** node command collapses a node's program into a single-stage `.textool` — promoting every `$param` as a widget, metadata and all. The manifest lands in your user tool store (`<user_dir>/tex_wrangle/tools/`), validated before it's written. (The richer multi-node collapse picker and dropping an installed tool back onto the canvas are the deferred frontend half — see the limits below.)

Under the hood that's `tex_tool.write_tool` on the backend, reachable through the `/tex_wrangle/publish_tool` route; `/tex_wrangle/list_tools` enumerates what you've installed. You can also hand-author the JSON and validate it with `tex build`, exactly like the stock tools do — they're generated by `tools/gen_stock_tools.py`, which validates and preflights every manifest before writing it, so a broken exemplar can't ship.

Sharing a tool is sharing the file. Because every stage's code is inline and no external name is ever resolved, the file is the whole thing — drop it in someone's tool store and it works, even if their TEX is a different version (a version that's genuinely too old fails cleanly at install via `min_engine`, with a legible message).

---

## Installing a shared tool is safe by default

A downloaded `.textool` is untrusted input — its `code` field is a program that TEX will eventually turn into Python. TEX treats it that way. The posture, straight from the design note:

- **Validate-only install.** Adding a tool to your library parses it, schema-checks it, and type-checks it — it does **not** run codegen or `torch.compile` unless you explicitly ask (`--warm`). Merely installing a tool cannot execute generated code.
- **Schema before compile.** Every structural check — JSON shape, sizes, param metadata — happens *before* any TEX source is parsed. A malformed manifest is rejected on shape alone.
- **The emitter can't be escaped.** User identifiers can only be `[A-Za-z_][A-Za-z0-9_]*` (the lexer is ASCII-only, so no Unicode look-alikes), and codegen namespaces every one of them — there's no path from a tool's identifier to a bare Python name like `__globals__`, `eval`, or `import`. String literals are emitted with `repr()`, so quotes and newlines can't break out. Unknown function names are rejected by the type checker before codegen ever runs. An adversarial-AST fuzz lane pins all of this.
- **Bounded parse cost.** Size limits cap what a *valid* tool can throw at the parser:

| Limit | Value |
|-------|-------|
| `MAX_TOOL_BYTES` | 512 KB (whole manifest) |
| `MAX_STAGES` | 16 |
| `MAX_PROMOTED_PARAMS` | 128 |
| `MAX_STAGE_CODE_BYTES` | 64 KB per stage |

**The honest caveat:** those limits bound *parse and compile* cost, not *cook* cost. A perfectly valid tool can still ask for a 8000-pixel `gauss_blur` and run your machine out of memory — exactly like a hand-written program can. Installing third-party tools carries the same memory-budget responsibility as running any TEX code you didn't write. That residual is stated, not silently "handled."

---

## What v1 doesn't do yet

Honest scope, so nothing surprises you:

| Not in v1 | Why / workaround |
|-----------|------------------|
| **Drop-an-installed-tool-as-a-node** | The backend is done and tested (`cook_tool`, `list_tools`, `tool_summary` all work); the ComfyUI node that renders a tool's widgets on the canvas is the deferred frontend half. Until it lands, a published tool is usable from the CLI and engine API — not yet droppable in the graph. |
| **Multiple image sources in a *fused* tool** | Fused tools take one external image. Multi-input blends are single-stage tools (Merge). |
| **Tool-references-tool nesting** | Everything is inline in one file, by design. |
| **Sequential fallback for unfusable chains** | An unfusable multi-stage tool is a build error, not a slow path. |
| **Sandboxed cook cost** | Resource limits bound compile, not cook (see the caveat above). |

---

## Where to go next

- **Never written TEX?** Start at [Learn TEX in 5 Minutes](Learn-TEX-in-5-Minutes) — the code inside a tool is just TEX.
- **Sockets and sliders:** [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters) — `@` inputs, named outputs, and the `$` widgets that become promoted params.
- **How fusion works:** [TEX Fusion](TEX-Fusion) — the machinery a fused tool bottles.
- **Look up a function:** [Function Reference](Function-Reference) — everything `gauss_blur`, `spow`, `smoothstep` and friends do.

The best next step, though, is to open `stock/grade.textool` in a text editor. It's a full-featured color grade in one readable file — the whole idea of a tool, in about sixty lines of JSON.
