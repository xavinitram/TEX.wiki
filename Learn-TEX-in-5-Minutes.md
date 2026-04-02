# Learn TEX in 5 Minutes

This page gets you from zero to working code. Each section builds on the last. Skip ahead if something is already obvious.

---

## Step 1  --  Passthrough (30 seconds)

Add a **TEX Wrangle** node (category: TEX). Type this into the code editor:

```c
@OUT = @image;
```

Connect any image to the `image` socket. Queue the prompt. You should see the same image out the other side.

**What just happened:** `@image` became an input socket because you referenced it. `@OUT` is the output. TEX scans your code and creates sockets automatically  --  no manual wiring or configuration.

You can use any name: `@photo`, `@base`, `@input`, `@A`. The socket name matches the code.

---

## Step 2  --  Simple math (1 minute)

```c
@OUT = @image * 0.5;
```

Halves the brightness of every pixel. Multiplication is per-pixel automatically  --  no loops, no indexing.

```c
@OUT = 1.0 - @image;
```

Inverts the image. Same idea.

```c
@OUT = @image * @mask;
```

Multiplies an image by a mask. Both `@image` and `@mask` become input sockets.

---

## Step 3  --  Blend two images (1 minute)

```c
f$blend = 0.5;
@OUT = lerp(@base, @overlay, $blend);
```

`lerp(a, b, t)` interpolates between `a` and `b` by factor `t`. With `t=0.5`, you get a 50/50 blend.

`f$blend = 0.5;` creates a **FLOAT widget** on the node. Change it without editing code. The `f` prefix means FLOAT. Use `i` for INT, `s` for STRING.

Connect two images to `base` and `overlay`.

---

## Step 4  --  Declare variables (1 minute)

```c
float brightness = luma(@image);
@OUT = vec3(brightness, brightness, brightness);
```

`float` declares a scalar variable. `luma()` computes perceptual brightness (works on vec3/vec4). `vec3(r, g, b)` constructs a color.

You can use the result multiple times:

```c
float gray = luma(@image);
float contrast = smoothstep(0.25, 0.75, gray);
@OUT = vec3(contrast, contrast, contrast);
```

---

## Step 5  --  Use built-in coordinates (1 minute)

```c
@OUT = vec3(u, v, 0.5);
```

`u` and `v` are normalized coordinates  --  `u` goes 0->1 left to right, `v` goes 0->1 top to bottom. This produces a UV gradient.

Other built-ins: `ix`, `iy` (pixel coords), `iw`, `ih` (image width and height), `px`, `py` (pixel step in UV space: `1/iw`, `1/ih`), `PI`, `TAU`, `E`.

> **Note:** Procedural code (no image inputs) needs something connected to set the output resolution. Connect a dummy image and read it with `vec3 _ref = @ref;`  --  this sets resolution without using the value.

---

## Step 6  --  Conditionals (1 minute)

```c
float gray = luma(@image);
if (gray > 0.5) {
    @OUT = vec3(1.0, 0.0, 0.0);  // bright pixels -> red
} else {
    @OUT = @image;               // dark pixels -> unchanged
}
```

`if/else` is **per-pixel**  --  it runs both branches and selects results pixel-by-pixel via `torch.where`. This is faster than you might expect because there's no branching overhead at the GPU level.

You can also use the ternary operator for simple cases:

```c
@OUT = (luma(@image) > 0.5) ? vec3(1.0) : vec3(0.0);
```

---

## Step 7  --  Multiple outputs

```c
f$strength = 1.0;
float gray = luma(@image);
@darkened = @image * vec3(1.0 - gray * $strength);
@brightness_mask = gray;
```

Any `@name` you write to becomes an output socket. Here `darkened` produces an IMAGE output and `brightness_mask` produces a MASK output. TEX infers the type from what you assigned.

Maximum 8 outputs per node.

---

## You now know the core of TEX

| Concept | Syntax |
|---------|--------|
| Input socket | `@image`, `@base`, `@any_name` |
| Output socket | `@OUT = ...`, `@name = ...` |
| FLOAT parameter | `f$strength = 0.5;` |
| INT parameter | `i$radius = 2;` |
| STRING parameter | `s$label = "hello";` |
| Variable | `float x = 0.0;` |
| Color | `vec2(a, b)`, `vec3(r, g, b)`, `vec4(r, g, b, a)` |
| UV coordinates | `u`, `v` (0->1) |
| Pixel coordinates | `ix`, `iy` (integers) |
| Image size | `iw`, `ih` |
| Pixel step | `px`, `py` (1/iw, 1/ih) |
| Conditional | `if (cond) { } else { }` |
| Ternary | `cond ? a : b` |

---

## What's next

- **Deeper syntax:** [Language Basics](Language-Basics)  --  types, operators, loops, channel access
- **Inputs and outputs:** [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)  --  sockets, type inference, named outputs
- **All 123 functions:** [Function Reference](Function-Reference)
- **Copy-paste examples:** [Examples and Recipes](Examples-and-Recipes)
- **Stuck?** [Troubleshooting](Troubleshooting)

The **?** button on any TEX node opens a quick-reference card in ComfyUI.
