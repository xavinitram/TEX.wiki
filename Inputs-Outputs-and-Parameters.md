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
f$strength = 0.5;     // FLOAT widget, default 0.5
i$radius = 2;         // INT widget, default 2
s$label = "hello";    // STRING widget, default "hello"
$blend = 0.75;        // FLOAT widget (no prefix → defaults to FLOAT)
```

Use `$name` in any expression to read the parameter's current value:

```c
f$strength = 0.5;
@OUT = @image * $strength;
```

### Parameter prefix reference

| Prefix | Widget type | Step | Default |
|--------|-------------|------|---------|
| `f` | FLOAT | 0.01 | 0.0 |
| `i` | INT | 1 | 0 |
| `s` | STRING | — | `""` |
| *(none)* | FLOAT | 0.01 | 0.0 |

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
**Settings → TEX Lazy: skip cooking unused inputs** (default on). Note that a
`@name` referenced *only* in a disabled branch no longer errors when its slot
is unwired — dead code doesn't demand wires.

## How sockets are created

The JavaScript extension in TEX scans your code on a 400ms debounce as you type. It finds `@name` references and creates/removes input sockets accordingly. It finds `$name` declarations and creates/removes widget controls.

This happens automatically. You never configure sockets in the ComfyUI node menu — just write the code.

---

## Related pages

- [Type Reference](Type-Reference) — full type system and promotion rules
- [Working with Images](Working-with-Images) — image-specific patterns
- [Working with Latents](Working-with-Latents) — latent-specific patterns
- [Working with Strings](Working-with-Strings) — string outputs and inputs
- [Language Basics](Language-Basics) — syntax reference
