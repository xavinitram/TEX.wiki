# Inputs, Outputs, and Parameters

The `@` and `$` prefixes are the core of how TEX talks to ComfyUI. This page explains exactly what they do, how types are inferred, and what you can control.

---

## `@` — Input and output bindings

`@name` references a node input or output. TEX scans your code and creates sockets automatically — you don't configure them anywhere.

### Input bindings

```c
@OUT = @image;          // "image" becomes an input socket
@OUT = @base + @mask;   // "base" and "mask" both become input sockets
```

Any `@name` that appears on the **right-hand side** of an expression (or in any expression) becomes an input socket.

Names can be anything: `@A`, `@image`, `@base_layer`, `@frame_5`. Descriptive names make your node self-documenting.

**Reserved input names:** `code`, `device`, `compile_mode` cannot be used as `@` binding names.

### Output bindings

```c
@OUT = some_expression;           // standard single output
@result = some_expression;        // named output
@mask = luma(@image);             // mask output
@debug = vec3(u, v, 0.0);        // extra debug output
```

Any `@name` that appears on the **left-hand side** of an assignment becomes an output socket.

You can have up to **8 outputs** per node.

### Multi-output

Write to multiple names in the same program:

```c
f$strength = 1.0;
@darkened = @image * $strength;
@luminance = luma(@image);
```

This produces two output sockets: `darkened` (IMAGE) and `luminance` (MASK). Types are auto-inferred from what you assigned — no configuration needed.

---

## Output type inference

TEX automatically infers the ComfyUI output type from the TEX type of the assigned expression:

| TEX type assigned | ComfyUI output type |
|-------------------|---------------------|
| `vec3` | IMAGE |
| `vec4` (no latent inputs) | IMAGE |
| `vec4` (any latent input connected) | LATENT |
| `float` | MASK |
| `int` | INT |
| `string` | STRING |

This means:
- Assigning a `vec3` produces an IMAGE socket
- Assigning a `float` (per-pixel scalar) produces a MASK socket
- If any input is a LATENT, `vec4` output becomes LATENT

```c
@OUT = vec3(gray, gray, gray);   // → IMAGE
@mask = luma(@image);            // → MASK (float)
@OUT = @latent * 1.1;            // → LATENT (because input is latent)
```

### `@OUT` vs named outputs

`@OUT` is a conventional name for a single output. There is nothing special about it — it's just a name. If you only write to `@OUT`, you get one output. If you write to `@result` and `@mask`, you get two outputs named `result` and `mask`.

---

## Typed `@` bindings (advanced)

You can prefix an `@` binding with a type hint to tell the type checker what to expect:

```c
f@intensity = ...   // hint: treat @intensity as FLOAT
i@count = ...       // hint: treat @count as INT
v@color = ...       // hint: treat @color as VEC3
```

| Prefix | Treats input as |
|--------|----------------|
| `f` | FLOAT |
| `i` | INT |
| `v` | VEC3 |
| `v4` | VEC4 |
| `s` | STRING |
| `img` | VEC3 (IMAGE) |
| `m` | FLOAT (MASK) |
| `l` | VEC4 (LATENT) |

This is usually unnecessary — TEX infers types from what you connect. Use it when you need to force a specific interpretation.

---

## `$` — Parameters (widget controls)

`$name` declares a parameter that becomes an **adjustable widget** on the node. Declare with a type prefix and a default value:

```c
f$strength = 0.5;                  // FLOAT widget, default 0.5
i$radius = 2;                      // INT widget, default 2
s$label = "hello";                 // STRING widget, default "hello"
b$enabled = 1;                     // BOOLEAN toggle
c$tint = "#FF8800";                // COLOR picker
v3$offset = vec3(1.0, 0.5, 0.0);   // VEC3 — three FLOAT inputs (X/Y/Z)
$blend = 0.75;                     // FLOAT widget (no prefix → defaults to FLOAT)
```

Use `$name` in any expression to read the parameter's current value:

```c
f$strength = 0.5;
@OUT = @image * $strength;
```

### Parameter prefix reference

| Prefix | Widget type | Default |
|--------|-------------|---------|
| `f` | FLOAT | 0.0 |
| `i` | INT | 0 |
| `s` | STRING | `""` |
| `b` | BOOLEAN | 0 (off) |
| `c` | COLOR | — |
| `v3` | VEC3 (three FLOAT inputs) | `vec3(0.0)` |
| *(none)* | FLOAT | 0.0 |

(Want to control the slider's range, step, and label? That's the [metadata block](#parameter-widget-metadata) below.)

### Declaration placement

Parameter declarations can appear anywhere in your code — they don't need to be at the top. However, declaring them at the top is a strong convention and makes your code much easier to read:

```c
// Good — parameters at the top
f$exposure = 0.0;
f$contrast = 1.0;

vec3 color = @image.rgb;
// ... rest of code uses $exposure and $contrast
```

### Default values

The default in the declaration is used as the initial widget value. If the parameter is never set (no widget, no code), it falls back to 0 (FLOAT/INT) or `""` (STRING).

---

## Parameter widget metadata

By default a FLOAT/INT slider gets a very wide range and a generic name. Since **v0.23** you can attach an optional **metadata block** to a parameter to shape its widget — the range it clamps to, how fast it steps, how many decimals it shows, and the label it displays. It rides right after the declaration, in square brackets, before the `;`:

```c
f$strength = 0.5 [min: 0, max: 2, step: 0.05, label: "Strength"];
@OUT = @image * $strength;
```

**What just happened:** the `strength` slider now clamps to the 0–2 range, carries a 0.05 step hint, and shows "Strength" as its name instead of `strength`. The value you read in code is still `$strength` — the label is display-only.

The default is optional. You can annotate a parameter that has no default at all:

```c
i$count [min: 1, max: 16];
```

### The keys the widget uses

| Key | What it does | Applies to | If omitted |
|-----|--------------|------------|------------|
| `min` | Lowest value the widget allows | FLOAT, INT | `-9999` |
| `max` | Highest value the widget allows | FLOAT, INT | `9999` |
| `step` | Step-size hint for the widget's increment (see the note below) | FLOAT, INT | `0.1` (FLOAT), `10` (INT) |
| `precision` | Decimal places shown in the widget | FLOAT, INT | `3` (FLOAT), `0` (INT) |
| `label` | Text shown as the widget's name (the `$name` you type in code is unchanged) | any widget | the parameter name |

`min` / `max` / `step` / `precision` only shape **number** widgets (FLOAT and INT). A STRING widget ignores them, but `label` still renames it.

**One honest note on `step`:** `min`, `max`, and `label` do exactly what they say — a hard clamp and a display name — and `precision` sets the decimals shown. `step` is a *hint*: ComfyUI's number widget works out the actual on-screen increment from `step` and `precision` together, and the exact feel can shift a little between ComfyUI versions. If a `step` ever looks ignored, set `precision` to the number of decimals you actually want to nudge by.

Here's a fuller example — a posterize with a tidy control surface:

```c
i$levels = 8 [min: 2, max: 32, label: "Levels"];
f$gain   = 0.0 [min: -2, max: 2, step: 0.1, precision: 2, label: "Gain"];
vec3 c = clamp(@image + vec3($gain), 0.0, 1.0);
@OUT = floor(c * float($levels)) / float($levels);
```

Compile that and you get two clean sliders: "Levels" clamped to 2→32 as whole numbers, and "Gain" clamped to −2…+2 and shown to two decimals.

### The rules (and what stays honest)

- **Literals only.** A metadata value must be a plain number (optionally negative) or a string. A binding ref or an expression inside the block is a **syntax error** — `f$x = 0.5 [min: $other];` won't compile. A widget schema can never smuggle in a computed value.
- **Keys are write-once.** Repeating a key in the same block (`[min: 0, min: 1]`) is an error.
- **The compiler doesn't police your ranges.** The type checker *ignores* metadata — a nonsensical range like `[min: 5, max: 1]` is not a compile error. Metadata is UI advice, not a constraint on the math.
- **Unknown keys are tolerated but do nothing.** `[foo: 3]` parses and compiles; only the five keys above are read by the widget. Stick to the known keys unless you're deliberately stashing hints for a tool manifest.

> **Tip:** there is no `tooltip` metadata key. Every parameter already gets an auto-generated hover tooltip that shows its type, how to declare it, and how to use it — you don't (and can't) set that from the metadata block.

---

## Resolution and procedural code

TEX derives output resolution from connected input tensors. If you write procedural code with no image inputs:

```c
@OUT = vec3(u, v, 0.5);   // no inputs — 1×1 output
```

The output will be 1×1 because there are no inputs to measure. To set the resolution, connect a "reference" image and read it (even if you don't use its value):

```c
vec4 _ref = @ref;         // connects @ref for resolution; value is unused
@OUT = vec3(u, v, 0.5);  // now outputs at @ref's resolution
```

The leading underscore in `_ref` is convention — it signals "I'm only connecting this for resolution."

---

## Lazy input cooking (skip upstream work automatically)

TEX only asks ComfyUI to cook the inputs your code can actually use. A wired
input that is never referenced — or is only referenced inside a branch your
current `$param` values disable — has its **entire upstream subgraph skipped**.

```glsl
// A cheap switch: only ONE of the two upstream branches ever cooks.
i$mode = 0;   // 0 = pass A, 1 = pass B
if ($mode > 0.5) { @OUT = @B; } else { @OUT = @A; }
```

With `$mode = 0`, the nodes feeding `@B` never run (and vice versa). Flip the
widget and the other branch cooks on the next queue. This also works when the
param itself is **wired** (e.g. from a Primitive node): the scalar cooks first,
then TEX decides which image branches it still needs.

What lazy cooking will **not** skip (on purpose):

- `@A * 0.0` — in float math `NaN * 0 = NaN`, so `@A` still matters.
- Inputs used on either side of `&&` / `||` — both sides always evaluate.
- Branches under a **per-pixel** condition (`if (luma(@Mask) > 0.5)`) — a
  vectorized if computes both branches and blends per pixel.
- Conditions gated on **string** params — they never fold.
- The **first wired image** when the code uses `u`/`v`/`iw`/`ih` or writes a
  constant — it defines the output resolution, so it always cooks.
- **LATENT** inputs — they decide output typing and precision.

If TEX cannot analyze the code (or the node is part of a fused chain), it
simply cooks everything, exactly like before. Toggle the feature in
**Settings → TEX Lazy: Skip cooking unused inputs** (default on). Note that a
`@name` referenced *only* in a disabled branch no longer errors when its slot
is unwired — dead code doesn't demand wires.

---

## Snippets — save and reuse blocks of code

A **snippet** is a named block of TEX code you can drop into the editor with one click. TEX ships a library of built-in example snippets, and you can save your own. Since **v0.23** your saved snippets are **server-backed**: they persist on the host, not just in your browser.

### Insert one

Right-click inside the code editor and hover **Snippets**. A cascading submenu opens with the built-in examples and your own, folded together. Click a leaf and its code is inserted at the cursor (replacing any selected text).

### Save your own

Select the code you want to keep (or select nothing to save the whole editor), open the **Snippets** submenu, and click **Save Snippet…**. Give it a name and press Save.

Use `/` in the name to create folders — `My Snippets/Blur` files the snippet under a *My Snippets* group in the menu, so a growing library stays organized:

```
Grade/Filmic
Grade/Contrast S-curve
Masks/Radial vignette
```

To rename or delete a snippet, open **Snippets → Manage Snippets…**.

### Where they live (and why that's nice)

User snippets are stored as a single JSON file in the host's per-user data directory:

```
<user_dir>/tex_wrangle/user_snippets.json
```

The editor's `localStorage` becomes an **offline cache** layered under that file: the frontend syncs from the server when you open the Snippets menu, and writes through to the server when you save. The practical payoff:

- Your snippets **survive a browser or cache wipe** — the source of truth is on disk, not in the browser.
- They **follow you across machines** that share the same ComfyUI user directory.
- They're a real, **git-versionable asset** you can back up or share.

If a save can't be made durable (read-only disk, for instance), the edit stays marked *pending* in the cache and is retried on the next sync, rather than being silently lost. On a headless host with no user directory (CLI runs, tests), the store falls back to a `user/` folder under the TEX cache directory, so nothing breaks — it just stays local.

---

## How sockets are created

The JavaScript extension in TEX scans your code on a 400ms debounce as you type. It finds `@name` references and creates/removes input sockets accordingly. It finds `$name` declarations and creates/removes widget controls — including reading any `[…]` metadata block to build the widget.

This happens automatically. You never configure sockets in the ComfyUI node menu — just write the code.

---

## Related pages

- [Type Reference](Type-Reference) — full type system and promotion rules
- [Working with Images](Working-with-Images) — image-specific patterns
- [Working with Latents](Working-with-Latents) — latent-specific patterns
- [Working with Strings](Working-with-Strings) — string outputs and inputs
- [Language Basics](Language-Basics) — syntax reference
