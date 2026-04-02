# Installation

TEX has no additional dependencies beyond PyTorch  --  everything it needs ships with a standard ComfyUI install.

---

## Requirements

- ComfyUI (desktop or portable)
- Python 3.10+
- PyTorch

Both Python and PyTorch are included in the standard ComfyUI installers.

---

## Option 1  --  ComfyUI Manager (recommended)

1. Open ComfyUI Manager
2. Search for **TEX Wrangle**
3. Click **Install**
4. Restart ComfyUI

---

## Option 2  --  Git clone

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/xavinitram/TEX.git TEX_Wrangle
```

Restart ComfyUI after cloning.

---

## Option 3  --  Manual download

1. Download the repository as a ZIP from GitHub
2. Extract into `ComfyUI/custom_nodes/TEX_Wrangle/`
3. Restart ComfyUI

---

## Verify the install

After restarting, right-click the ComfyUI canvas and look for **TEX Wrangle** under the **TEX** category. If it appears, you're ready.

---

## Your first node

1. Add a **TEX Wrangle** node
2. Connect an image source to the `image` input socket
3. The default code does a grayscale conversion  --  queue the prompt
4. You should see output

The **?** button on the node opens an in-node quick reference card covering all built-in functions and variables.

---

## Platform notes

### GPU (CUDA)

Set **device** to `cuda` on the TEX node, or leave it on `auto`  --  TEX will follow the device of its input tensors. No extra setup needed.

### torch.compile on Windows

The `torch_compile` compile mode uses PyTorch's JIT compiler. For full `inductor` backend support on Windows, install **Visual Studio Build Tools** with the "Desktop development with C++" workload.

Without it:
- GPU falls back to `cudagraphs`
- CPU runs in eager mode

The default `none` compile mode works everywhere without any extra setup and is appropriate for most use cases.

### ComfyUI portable (Windows)

Use the ComfyUI portable Python environment to run any command-line operations. The path is typically `ComfyUI_windows_portable\python_embeded\python.exe`.

---

## Cache directory

TEX creates a `.tex_cache/` directory inside `TEX_Wrangle/` to store compiled programs on disk. This directory is gitignored and safe to delete if you want to clear the cache.

---

**Next:** [Learn TEX in 5 Minutes](Learn-TEX-in-5-Minutes)
