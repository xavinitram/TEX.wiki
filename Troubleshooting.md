# Troubleshooting

Common errors, confusing behaviors, and how to fix them. Red text on a TEX node means something went wrong  --  read the message, it includes line and column numbers.

---

## Syntax errors

### `Missing ';'` or `Expected ';'`

Every statement in TEX requires a semicolon at the end.

```c
float x = 0.5    // ✗  --  missing semicolon
float x = 0.5;   // ✓
```

### `Unexpected token`

Often caused by a typo in a type name, operator, or forgotten closing brace.

```c
float x = 0,5;   // ✗  --  comma instead of dot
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
float x = @image;       // ✗  --  image is vec4, not float
float x = @image.r;     // ✓  --  single channel
float x = luma(@image); // ✓  --  scalar brightness
```

### `Vector constructor arguments must be scalar`

`vec3()` and `vec4()` take scalar arguments. You can't pass a vec3 to a vec3 constructor directly:

```c
vec3 bad  = vec3(@image);          // ✗  --  @image is vec3/vec4
vec3 good = @image.rgb;            // ✓  --  swizzle
vec4 p    = vec4(@rgb.r, @rgb.g, @rgb.b, 1.0);  // ✓  --  explicit channels
```

Exception: the single-argument broadcast form `vec3(1.0)` is valid.

### `String operation on numeric type` / `Numeric operation on string type`

Strings and numbers do not coerce automatically. Convert explicitly:

```c
string s = "val_" + 42;           // ✗  --  can't + string and int
string s = "val_" + str(42);      // ✓
float f = @str_input + 1.0;       // ✗  --  can't add string and float
float f = to_float(@str_input) + 1.0;  // ✓
```

### `Matrix cannot be assigned to output binding`

Matrices are internal only. Extract the result before outputting:

```c
@OUT = my_mat;               // ✗  --  matrix not a valid output
@OUT = my_mat * @image.rgb;  // ✓  --  output the transformed vector
```

---

## Variable errors

### `Variable 'v' already declared` (or `u`, `ix`, `iy`, etc.)

Built-in variables are pre-defined in every TEX program. You cannot redeclare them:

```c
float v = 0.0;    // ✗  --  'v' is the built-in normalized Y coordinate
float val = 0.0;  // ✓  --  pick a different name
```

**Full list of reserved names:** `ix`, `iy`, `u`, `v`, `iw`, `ih`, `px`, `py`, `fi`, `fn`, `ic`, `PI`, `TAU`, `E`

### `Undefined variable 'x'`

Variable used before declaration, or a typo in the name:

```c
@OUT = result;              // ✗  --  'result' not declared
float result = luma(@image);
@OUT = result;              // ✓  --  declare first, use second
```

### `Variable 'x' already declared`

Redeclaring in the same scope:

```c
float x = 0.0;
float x = 1.0;   // ✗  --  already declared in this scope
x = 1.0;         // ✓  --  assignment (not declaration)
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
vec3 _ref = @ref;        // connect any image to @ref
@OUT = vec3(u, v, 0.5); // now outputs at @ref's resolution
```

### My MASK output is all black or all white

`step()` produces a hard binary mask. `smoothstep()` gives a soft transition. If your threshold is too high or too low:

```c
@mask = step($threshold, luma(@image));
// If all black: threshold too high  --  lower it
// If all white: threshold too low  --  raise it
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
@OUT = @latent.rgb;     // ✗  --  vec3 -> IMAGE (wrong)
@OUT = @latent * 1.1;   // ✓  --  vec4 -> LATENT (correct, latent is vec4)
```

---

## Behavioral gotchas

### Both branches of `if/else` always execute

TEX's `if/else` is vectorized via `torch.where`. Both branches run for all pixels. Results are selected per-pixel. This means:

- Expensive operations in both branches both incur cost
- Code in either branch that errors will error on all pixels (not just the selected ones)
- This is **by design**  --  it's what enables GPU efficiency

### `for` loop seems slow / hits an error

For loops have a maximum of 1024 iterations. Very large loop counts are an error. For large convolutions, consider whether you can reformulate the problem.

```c
for (int i = 0; i < 10000; i++) { ... }  // ✗  --  exceeds 1024
```

### Array index out of bounds is silent

Out-of-bounds array access clamps to `[0, size-1]` without an error. If your results look wrong, check your array indexing logic.

### `v` conflict with VEX / other shading languages

In VEX and other contexts, `v` often refers to a surface normal or velocity. In TEX, `v` is the normalized Y coordinate (0->1, top to bottom). Always declare your own variables with names that don't clash.

---

## torch.compile issues

### First run is very slow with `torch_compile`

The `torch_compile` mode has a one-time tracing overhead (1 - 5 seconds on first call). Subsequent runs are faster. This is expected behavior.

### `torch_compile` errors on Windows

For full inductor backend support on Windows, install Visual Studio Build Tools with the "Desktop development with C++" workload. Without it:
- GPU falls back to `cudagraphs`
- CPU runs in eager mode (same speed as `none` mode)

The default `none` mode works everywhere.

---

## Error messages reference

| Error | Meaning | Fix |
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

---

## Still stuck?

Click the **?** button on any TEX node for the in-node quick reference.

Check the [Examples and Recipes](Examples-and-Recipes) page for working code that covers your use case.

File issues at: **https://github.com/xavinitram/TEX/issues**
