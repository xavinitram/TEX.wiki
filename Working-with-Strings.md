# Working with Strings

TEX has first-class string support for text processing  --  filename construction, tag formatting, prompt manipulation, and metadata extraction.

---

## String basics

Strings are **scalar**  --  not per-pixel. A string operation runs once per node invocation, not once per pixel. This makes strings suitable for building names, labels, and paths, but not for pixel-level decisions.

```c
string greeting = "hello world";
string path = "C:\\output\\file.png";   // backslash needs escaping
```

Escape sequences: `\"`, `\\`, `\n`, `\t`, `\r`.

---

## String inputs

Connect a ComfyUI STRING to a `@name` socket. Typed prefix `s` is optional but can clarify intent:

```c
string filename = @prefix;    // reads string input @prefix
// or with explicit type hint:
// string filename = s@prefix;
```

String parameters work the same way:

```c
s$prefix = "image";      // STRING widget, default "image"
s$suffix = ".png";       // STRING widget
```

---

## String outputs

Assign a string to `@name`:

```c
@OUT = filename;         // STRING output socket
```

Output type is inferred as STRING automatically.

---

## Operators

### Concatenation

```c
string full = "hello" + " " + "world";   // "hello world"
string path = $prefix + "_" + $suffix;
```

### Comparison

```c
float eq  = ("abc" == "abc");   // 1.0
float neq = ("abc" != "xyz");   // 1.0
```

String comparisons return 0.0/1.0, not a bool. Use in conditions:

```c
if ((@tag == "portrait")) {
    // ...
}
```

### No numeric coercion

Strings do not automatically convert to numbers and vice versa:

```c
string label = "frame_" + 42;     // ✗  --  type error
string label = "frame_" + str(42); // ✓  --  use str()
```

---

## String functions

### Conversion

| Function | Signature | Description |
|----------|-----------|-------------|
| `str(x)` | `number -> string` | Convert any numeric value to string |
| `string(x)` | `number -> string` | Alias for `str()` |
| `to_int(s)` | `string -> int` | Parse integer from string |
| `to_float(s)` | `string -> float` | Parse float from string |

```c
string label = "value_" + str(42);         // "value_42"
string pi_str = str(PI);                   // "3.141592..."
float n = to_float("3.14");               // 3.14
int i = to_int("42");                     // 42
```

### Case and whitespace

| Function | Signature | Description |
|----------|-----------|-------------|
| `lower(s)` | `string -> string` | Convert to lowercase |
| `upper(s)` | `string -> string` | Convert to uppercase |
| `strip(s)` | `string -> string` | Remove leading/trailing whitespace |
| `lstrip(s)` | `string -> string` | Remove leading whitespace only |
| `rstrip(s)` | `string -> string` | Remove trailing whitespace only |

```c
@OUT = lower(strip(@tag));    // normalize a tag
```

### Search and test

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `len(s)` | `string -> float` | Length | Character count |
| `contains(s, sub)` | `string, string -> float` | 1.0/0.0 | True if sub is found |
| `startswith(s, prefix)` | `string, string -> float` | 1.0/0.0 | Prefix check |
| `endswith(s, suffix)` | `string, string -> float` | 1.0/0.0 | Suffix check |
| `find(s, sub)` | `string, string -> float` | Index or -1.0 | Position of sub |
| `count(s, sub)` | `string, string -> float` | count | Number of occurrences of sub |
| `matches(s, pattern)` | `string, string -> float` | 1.0/0.0 | True if regex pattern matches |
| `char_at(s, index)` | `string, int -> string` | character | Character at 0-based index |

```c
float has_tag = contains(@prompt, "portrait");
float is_png  = endswith(@filename, ".png");
float pos     = find(@text, "error");        // -1.0 if not found
float n       = count(@text, "the");         // count occurrences
float ok      = matches(@name, "^img_\\d+$"); // regex check
```

### Manipulation

| Function | Signature | Description |
|----------|-----------|-------------|
| `replace(s, old, new)` | `string, string, string -> string` | Replace all occurrences |
| `substr(s, start)` | `string, number -> string` | Substring from start |
| `substr(s, start, len)` | `string, number, number -> string` | Substring with length limit |
| `sanitize_filename(s)` | `string -> string` | Remove characters illegal in filenames |
| `split(s, sep)` | `string, string -> string[]` | Split string into array by separator |
| `pad_left(s, len, char)` | `string, int, string -> string` | Pad on the left to given length |
| `pad_right(s, len, char)` | `string, int, string -> string` | Pad on the right to given length |
| `format(fmt, ...)` | `string, ... -> string` | Format string with positional arguments |
| `repeat(s, n)` | `string, int -> string` | Repeat string n times |
| `str_reverse(s)` | `string -> string` | Reverse a string |

```c
string clean = replace(@filename, " ", "_");     // spaces -> underscores
string ext   = substr(@filename, find(@filename, "."));   // extract extension
string safe  = sanitize_filename(@path);
string padded = pad_left(str(fi), 4, "0");       // "0001", "0042", etc.
string[] parts = split(@tags, ",");              // split comma-separated tags
```

---

### Hash functions

| Function | Signature | Description |
|----------|-----------|-------------|
| `hash(s)` | `string -> string` | SHA-256 hash of string |
| `hash_float(s)` | `string -> float` | Numeric hash in range [0.0, 1.0) |
| `hash_int(s)` | `string -> int` | Integer hash |

```c
string h = hash(@input);              // deterministic hash
float seed = hash_float(@filename);   // pseudo-random seed from filename
```

---

## Common recipes

### Build a dynamic filename

```c
s$prefix = "image";
s$suffix = ".png";

string name = $prefix + "_processed_" + $suffix;
@OUT = sanitize_filename(name);
```

### Normalize a tag

```c
@OUT = lower(strip(@text));    // "  Portrait " -> "portrait"
```

### Conditional string logic

```c
string mode = @input_mode;
if (mode == "dark") {
    @OUT = "processing dark mode";
} else {
    @OUT = "processing light mode";
}
```

### Frame-indexed filename

```c
s$base = "frame";
string idx = str(int(fi));              // frame index as string
@OUT = $base + "_" + idx + ".png";
```

---

## String arrays

You can create fixed-size arrays of strings:

```c
string tags[] = {"portrait", "landscape", "abstract"};
tags = sort(tags);              // alphabetical sort
@OUT = join(tags, ", ");        // "abstract, landscape, portrait"
```

See [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices) for full array coverage.

---

## Mixed string + image programs

String and numeric/tensor code can coexist. Strings are scalar, tensors are spatial  --  they don't interact unless you explicitly convert:

```c
// Image processing + string label  --  two separate outputs
float gray = luma(@image);
@gray_image = vec3(gray, gray, gray);

string filename = @base_name + "_gray.png";
@filename_out = sanitize_filename(filename);
```

---

## Related pages

- [Vectors, Arrays, and Matrices](Vectors-Arrays-and-Matrices)  --  string arrays
- [Inputs, Outputs, and Parameters](Inputs-Outputs-and-Parameters)  --  string parameters and sockets
- [Function Reference](Function-Reference)  --  complete string function signatures
