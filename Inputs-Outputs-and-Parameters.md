# Inputs, Outputs, and Parameters

The `@` and `$` prefixes are the core of how TEX talks to ComfyUI. This page explains exactly what they do, how types are inferred, and what you can control.

---

## `@`  --  Input and output bindings

`@name` references a node input or output. TEX scans your code and creates sockets automatically  --  you don't configure them anywhere.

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

This produces two output sockets: `darkened` (IMAGE) and `luminance` (MASK). Types are auto-inferred from what you assigned  --  no configuration needed.

---

## Output type inference

TEX automatically infers the ComfyUI output type from the TEX type of the assigned expression:

| TEX type assigned | ComfyUI output type |
|-------------------|---------------------|
| `vec2` | IMAGE (auto-padded to 3 channels) |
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
@OUT = vec3(gray, gray, gray);   // -> IMAGE
@mask = luma(@image);            // -> MASK (float)
@OUT = @latent * 1.1;            // -> LATENT (because input is latent)
```

### `@OUT` vs named outputs

`@OUT` is a conventional name for a single output. There is nothing special about it  --  it's just a name. If you only write to `@OUT`, you get one output. If you write to `@result` and `@mask`, you get two outputs named `result` and `mask`.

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

This is usually unnecessary  --  TEX infers types from what you connect. Use it when you need to force a specific interpretation.

---

## `$`  --  Parameters (widget controls)

`$name` declares a parameter that becomes an **adjustable widget** on the node. Declare with a type prefix and a default value:

```c
f$strength = 0.5;                   // FLOAT slider
i$radius = 2;                       // INT spinner
s$label = "hello";                  // STRING text input
b$enabled = 1;                      // BOOLEAN toggle (0/1)
c$tint = "#FF8800";                 // COLOR picker
v3$offset = vec3(1.0, 0.5, 0.0);   // VEC3 (X/Y/Z float inputs)
v2$pos = vec2(0.5, 0.5);           // VEC2 (X/Y float inputs)
$blend = 0.75;                      // FLOAT (no prefix defaults to FLOAT)
```

Use `$name` in any expression to read the parameter's current value:

```c
f$strength = 0.5;
@OUT = @image * $strength;
```

### Parameter prefix reference

| Prefix | Widget type | Default | Notes |
|--------|-------------|---------|-------|
| `f` | FLOAT slider | 0.0 | Step 0.01, range -9999 to 9999 |
| `i` | INT spinner | 0 | Step 1 |
| `s` | STRING text | `""` | |
| `b` | BOOLEAN toggle | 0 | Checkbox, passes 0.0 or 1.0 |
| `c` | COLOR picker | `"#000000"` | Native color wheel, passes RGB vec3 |
| `v2` | VEC2 floats | `vec2(0,0)` | Two labeled X/Y inputs on one line |
| `v3` | VEC3 floats | `vec3(0,0,0)` | Three labeled X/Y/Z inputs on one line |
| *(none)* | FLOAT slider | 0.0 | Same as `f` prefix |

### Color and vector parameters

Color parameters show a native color picker. The value is passed to your code as a `vec3` with RGB components in 0-1 range:

```c
c$tint = "#FF8800";
@OUT = @image * $tint;   // multiply image by the chosen color
```

Vector parameters show labeled float inputs (X, Y, Z) on a single widget line. They can also accept wire connections (IMAGE, MASK) to override the widget:

```c
v3$offset = vec3(0.0, 0.0, 0.0);
@OUT = sample(@image, u + $offset.x * px, v + $offset.y * py);
```

### Declaration placement

Parameter declarations can appear anywhere in your code  --  they don't need to be at the top. However, declaring them at the top is a strong convention and makes your code much easier to read:

```c
// Good  --  parameters at the top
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
@OUT = vec3(u, v, 0.5);   // no inputs  --  1×1 output
```

The output will be 1×1 because there are no inputs to measure. To set the resolution, connect a "reference" image and read it (even if you don't use its value):

```c
vec3 _ref = @ref;         // connects @ref for resolution; value is unused
@OUT = vec3(u, v, 0.5);  // now outputs at @ref's resolution
```

The leading underscore in `_ref` is convention  --  it signals "I'm only connecting this for resolution."

---

## How sockets are created

The JavaScript extension in TEX scans your code on a 400ms debounce as you type. It finds `@name` references and creates/removes input sockets accordingly. It finds `$name` declarations and creates/removes widget controls.

This happens automatically. You never configure sockets in the ComfyUI node menu  --  just write the code.

---

## Related pages

- [Type Reference](Type-Reference)  --  full type system and promotion rules
- [Working with Images](Working-with-Images)  --  image-specific patterns
- [Working with Latents](Working-with-Latents)  --  latent-specific patterns
- [Working with Strings](Working-with-Strings)  --  string outputs and inputs
- [Language Basics](Language-Basics)  --  syntax reference
