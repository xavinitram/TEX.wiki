# Troubleshooting

Common errors, confusing behaviors, and how to fix them. Red text on a TEX node means something went wrong — read the message, it includes line and column numbers.

Not every message is fatal, though. TEX has two severities: **errors** stop the compile (red text), and **warnings** are advice you can ignore (see [Warnings](#warnings-theyre-advice-not-errors) below). Every diagnostic also carries a stable code — `E3200`, `W7001`, and so on — that links to the [Error Codes](Error-Codes) reference.

---

## Warnings (they're advice, not errors)

Starting in v0.23, the compiler emits **warnings** as well as errors — the `W7xxx` family. A warning is advice, not a stop sign: the program still compiles, still runs, and produces exactly the same output. TEX is just pointing at something that's *usually* a mistake — a leftover variable, an input you forgot to use, a name that hides another.

**Where you see them:** in the code editor, as advisory squiggles that are distinct from the red text of a real error. They never turn the node red and never block the queue. If you're scripting, `tex_api.check(source, types)` returns errors *and* warnings in a single non-raising pass — each diagnostic carries a `.severity` of `"warning"` or `"error"` so you can tell them apart.

### W7001 — unused variable

You declared a local and never read it. Almost always a typo or a leftover from an edit.

```c
float unused = 3.0;               // ⚠ W7001 — declared but never used
@OUT = vec4(@image.rgb, 1.0);
```

> Variable 'unused' is declared but never used.

**Fix:** use the variable, or delete the line. If you *meant* to use it, check for a typo at the place you thought you were reading it.

### W7002 — unused input

An input socket is wired on the node, but your code never references it.

```c
// @extra is connected on the node, but the code never mentions it
@OUT = vec4(0.0, 0.0, 0.0, 1.0);   // ⚠ W7002 on @extra
```

> Input '@extra' is connected but never used.

**Fix:** reference it with `@extra`, or disconnect the wire.

### W7003 — name shadowing

One name quietly hides another. Two flavors, one code:

**A local hides a variable from an outer scope:**

```c
float x = 1.0;
for (int i = 0; i < 2; i++) {
    float x = 2.0;                 // ⚠ W7003 — inner x hides the outer x
    @OUT = vec4(x, 0.0, 0.0, 1.0);
}
```

> 'x' shadows a variable from an outer scope.

**A `$parameter` shares a name with a built-in:**

```c
f$time = 0.5;                      // ⚠ W7003 — $time vs. the built-in time
@OUT = vec4($time, 0.0, 0.0, 1.0);
```

> Parameter '$time' shares its name with the built-in 'time'.

Both are perfectly legal — the nested scope (or the `$` sigil) keeps the two names distinct — but they're easy to misread. Rename one and the ambiguity is gone.

> **Not the same as the redeclaration error.** Declaring a plain variable with a built-in's name at the *top* level (`float v = 0.0;`) is the hard error `E3001` — see [Variable 'v' already declared](#variable-v-already-declared-or-u-ix-iy-etc) below. W7003 only fires for the cases that are *allowed but risky*: an inner scope shadowing an outer one, or a `$param` reusing a built-in name.

**More in the family.** The `W7xxx` group also includes `W7004` (your program pins a *newer* TEX language version than this engine implements, via a leading `//!tex X.Y` pragma) and `W7005` (a spatial op reading a buffer tagged as a non-linear color space — the gamma-space "halo" hazard). The [Error Codes](Error-Codes) page lists the complete set.

---

## Syntax errors

### `Missing ';'` or `Expected ';'`

Every statement in TEX requires a semicolon at the end.

```c
float x = 0.5    // ✗ — missing semicolon
float x = 0.5;   // ✓
```

### `Unexpected token`

Often caused by a typo in a type name, operator, or forgotten closing brace.

```c
float x = 0,5;   // ✗ — comma instead of dot
float x = 0.5;   // ✓
```

### `Unterminated block comment`

Block comments must be closed:

```c
/* this comment is not closed   // ✗
/* this is fine */              // ✓
```

---

## Type errors

### `Type mismatch: cannot assign VEC4 to FLOAT`

You're assigning a vector where a scalar is expected. Use channel access to extract a single value:

```c
float x = @image;       // ✗ — image is vec4, not float
float x = @image.r;     // ✓ — single channel
float x = luma(@image); // ✓ — scalar brightness
```

### `Vector constructor arguments must be scalar`

`vec3()` and `vec4()` take scalar arguments. You can't pass a vec3 to a vec3 constructor directly:

```c
vec3 bad  = vec3(@image);          // ✗ — @image is vec3/vec4
vec3 good = @image.rgb;            // ✓ — swizzle
vec4 p    = vec4(@rgb.r, @rgb.g, @rgb.b, 1.0);  // ✓ — explicit channels
```

Exception: the single-argument broadcast form `vec3(1.0)` is valid.

### `String operation on numeric type` / `Numeric operation on string type`

Strings and numbers do not coerce automatically. Convert explicitly:

```c
string s = "val_" + 42;           // ✗ — can't + string and int
string s = "val_" + str(42);      // ✓
float f = @str_input + 1.0;       // ✗ — can't add string and float
float f = to_float(@str_input) + 1.0;  // ✓
```

### `Matrix cannot be assigned to output binding`

Matrices are internal only. Extract the result before outputting:

```c
@OUT = my_mat;               // ✗ — matrix not a valid output
@OUT = my_mat * @image.rgb;  // ✓ — output the transformed vector
```

---

## Variable errors

### `Variable 'v' already declared` (or `u`, `ix`, `iy`, etc.)

Built-in variables are pre-defined in every TEX program. You cannot redeclare them:

```c
float v = 0.0;    // ✗ — 'v' is the built-in normalized Y coordinate
float val = 0.0;  // ✓ — pick a different name
```

**Full list of reserved names:** `ix`, `iy`, `u`, `v`, `iw`, `ih`, `px`, `py`, `fi`, `fn`, `ic`, `frame`, `fps`, `time`, `PI`, `TAU`, `E`

(Reusing one of these names *inside a nested scope* isn't an error — it's the [W7003 shadow warning](#w7003--name-shadowing) instead.)

### `Undefined variable 'x'`

Variable used before declaration, or a typo in the name:

```c
@OUT = result;              // ✗ — 'result' not declared
float result = luma(@image);
@OUT = result;              // ✓ — declare first, use second
```

### `Variable 'x' already declared`

Redeclaring in the same scope:

```c
float x = 0.0;
float x = 1.0;   // ✗ — already declared in this scope
x = 1.0;         // ✓ — assignment (not declaration)
```

---

## Input and binding errors

### `TEX code references @name but no input is connected`

Your code references `@image` but nothing is connected to the `image` socket. Either:
1. Connect something to the socket, or
2. Remove the reference from your code

### `TEX code references $name but no value provided`

A `$parameter` was used in your code but no widget or default exists. Add a declaration:

```c
f$strength = 0.5;    // add this line before using $strength
@OUT = @image * $strength;
```

### `TEX program must assign to at least one output`

Your code doesn't write to any `@name`. Add an output:

```c
// This does nothing:
float gray = luma(@image);

// This produces output:
float gray = luma(@image);
@OUT = vec3(gray, gray, gray);
```

---

## Output and resolution issues

### My output is 1×1

TEX derives output resolution from connected input tensors. With no inputs, the output is 1×1.

**Fix:** For procedural code, connect a reference image to set resolution:

```c
vec4 _ref = @ref;        // connect any image to @ref
@OUT = vec3(u, v, 0.5); // now outputs at @ref's resolution
```

### My MASK output is all black or all white

`step()` produces a hard binary mask. `smoothstep()` gives a soft transition. If your threshold is too high or too low:

```c
@mask = step($threshold, luma(@image));
// If all black: threshold too high — lower it
// If all white: threshold too low — raise it
// For soft transitions: use smoothstep instead
```

### My IMAGE output looks like a mask (gray)

You assigned a `float` to `@OUT`, which becomes a MASK, not IMAGE. Wrap it in `vec3`:

```c
float brightness = luma(@image);
@OUT = brightness;                  // MASK output (gray socket)
@OUT = vec3(brightness, brightness, brightness);  // IMAGE output (orange socket)
```

### Output is IMAGE instead of LATENT

TEX outputs LATENT only when **both**:
1. An input is a LATENT tensor
2. The output expression is `vec4`

```c
@OUT = @latent.rgb;     // ✗ — vec3 → IMAGE (wrong)
@OUT = @latent * 1.1;   // ✓ — vec4 → LATENT (correct, latent is vec4)
```

---

## Behavioral gotchas

### Both branches of `if/else` always execute

TEX's `if/else` is vectorized via `torch.where`. Both branches run for all pixels. Results are selected per-pixel. This means:

- Expensive operations in both branches both incur cost
- Code in either branch that errors will error on all pixels (not just the selected ones)
- This is **by design** — it's what enables GPU efficiency

### `break`/`continue`/`return` inside a per-pixel `if` fires for every pixel

If a `break`, `continue`, or `return` sits under an `if` whose condition varies per pixel (reads
an `@` input or `u`/`v`/`ix`/`iy`), it fires for **every** pixel the moment **any** pixel's
condition is true — not just the pixel that matched. This is the default (`0.23`/`0.24`)
behavior and it's the #1 surprise in a "find the first bright pixel" style loop.

```c
// Breaks for EVERY pixel the moment ANY pixel matches — not just that one.
float found = -1.0;
for (int i = 0; i < 8; i++) {
    if (fetch(@A, ix + i, iy).r > 0.9) {
        found = float(i);
        break;
    }
}
```

**Fix, without a pragma:** replace the break with a flag the body checks instead:

```c
float found = -1.0;
float hit = 0.0;
for (int i = 0; i < 8; i++) {
    if (hit < 0.5 && fetch(@A, ix + i, iy).r > 0.9) {
        found = float(i);
        hit = 1.0;
    }
}
```

**Fix, with the pragma:** add `//!tex 0.25` as the program's first line and `break`/`continue`/
`return` get real per-pixel masked semantics — see [Language Basics](Language-Basics#masked-per-pixel-control-flow-tex-025).

### `for` loop seems slow / hits an error

For loops have a maximum of 1024 iterations. Very large loop counts are an error. For large convolutions, consider whether you can reformulate the problem.

```c
for (int i = 0; i < 10000; i++) { ... }  // ✗ — exceeds 1024
```

### Array index out of bounds is silent

Out-of-bounds array access clamps to `[0, size-1]` without an error. If your results look wrong, check your array indexing logic.

### `v` conflict with VEX / other shading languages

In VEX and other contexts, `v` often refers to a surface normal or velocity. In TEX, `v` is the normalized Y coordinate (0→1, top to bottom). Always declare your own variables with names that don't clash. (If you do reuse a built-in name inside a nested scope, TEX flags it with the [W7003 shadow warning](#w7003--name-shadowing) so you notice.)

---

## torch.compile issues

### First run is very slow with `torch_compile`

The `torch_compile` mode has a one-time tracing overhead (1–5 seconds on first call). Subsequent runs are faster. This is expected behavior.

### `torch_compile` errors on Windows

For full inductor backend support on Windows, install Visual Studio Build Tools with the "Desktop development with C++" workload. Without it:
- GPU falls back to `cudagraphs`
- CPU runs in eager mode (same speed as `none` mode)

The default `none` mode works everywhere.

### A noise function used to fail the whole cook — now it just warns

Noise functions (`perlin`, `simplex`, `fbm`, `worley_f1`, …) can compile to a small native kernel
for speed. On Windows, a system policy — Smart App Control, an antivirus, a locked-down machine
image — can block that just-compiled kernel from loading. Previously, that made the whole cook
fail. It no longer does: TEX now falls back to its ordinary (pixel-identical) eager noise path
and prints a one-time warning instead of erroring. Once a block is detected, TEX skips retrying
the native kernel for the rest of that process, so you only pay for the failed attempt once, not
on every cook. There's nothing to configure — you'll just see a warning the first time it happens
and your images render at the same quality either way.

---

## Error and warning code reference

Every diagnostic — error or warning — carries a stable `ENNNN` / `WNNNN` code grouped by compiler phase. The [Error Codes](Error-Codes) page is the complete, generated reference (it now covers `E0` internal, `E1`–`E6` lexer through runtime, `E7` host I/O, `E9` tools, and the `W7` warnings). The quick table below covers the ones you'll hit most:

| Code / message | Meaning | Fix |
|-------|---------|-----|
| `Undefined variable 'x'` | Used before declaration | Add `float x = ...;` first |
| `Type mismatch: cannot assign VEC4 to FLOAT` | Vector assigned to scalar | Use `.r` or `luma()` |
| `Vector constructor arguments must be scalar` | Passing vec to vec3/vec4 | Use channel access or reconstruct |
| `Unknown function 'foo'` | Typo or unsupported function | Check the ? help popup |
| `Array size exceeds maximum (1024)` | Array too large | Reduce size |
| `TEX program must assign to at least one output` | No `@OUT` written | Add `@name = ...;` |
| `Variable 'x' already declared` | Double declaration | Remove the second declaration |
| `[line:col] Expected ';'` | Missing semicolon | Add `;` at end of statement |
| `Loop iteration count X exceeds maximum 1024` | For loop too large | Reduce iteration count |
| `W7001` unused variable | Local declared but never read | Use it or delete it (not fatal) |
| `W7002` unused input | Wired input never referenced | Reference it or unwire it (not fatal) |
| `W7003` name shadowing | Inner name hides an outer one / a built-in | Rename to disambiguate (not fatal) |

---

## Still stuck?

Click the **?** button on any TEX node for the in-node quick reference.

Look up any `ENNNN` / `WNNNN` code on the [Error Codes](Error-Codes) page.

Check the [Examples and Recipes](Examples-and-Recipes) page for working code that covers your use case.

File issues at: **https://github.com/xavinitram/TEX/issues**
