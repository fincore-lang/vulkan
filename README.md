# finc-vulkan

Pure-FinCore Vulkan 1.0/1.3 C FFI bindings (`libvulkan.so.1`, zero GC).

## Installation

```bash
finc get github.com/fincore-lang/finc-vulkan@v0.4.0
```

`finc.mod` automatically inherits `link vulkan` from this module — consumers do not need to declare `link vulkan` themselves.

## Usage

```go
import vk "github.com/fincore-lang/finc-vulkan"
```

Window/surface creation is intentionally decoupled (pair with [`github.com/fincore-lang/finc-window`](https://github.com/fincore-lang/finc-window) or any Wayland/X11/GLFW toolkit).
