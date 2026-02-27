# Review Build Tools — VS Code Environment Setup

## Directory Contents

```
build-tools/
├── .vscode/
│   ├── c_cpp_properties.json   # IntelliSense config (host + RP2350)
│   ├── cmake-kits.json         # CMake kit definitions
│   ├── extensions.json         # Recommended VS Code extensions
│   ├── launch.json             # Debug configurations (GDB + Cortex-Debug)
│   ├── settings.json           # Workspace settings (CMake, formatter)
│   └── tasks.json              # Build/test/clean tasks
├── .clang-format               # Barr-C:2018 formatting rules
└── SETUP.md                    # This file
```

## Path Placeholders

All path-dependent values use `ENTERPATHHERE` as a placeholder. Replace with
your local Pico SDK installation path before use.

**Typical replacement on Windows:**
```
ENTERPATHHERE  →  C:/Users/<username>/.pico-sdk
```

**Typical replacement on Linux/macOS:**
```
ENTERPATHHERE  →  /home/<username>/.pico-sdk
```

### Files containing ENTERPATHHERE

| File | Count | What to replace |
|------|-------|-----------------|
| `.vscode/c_cpp_properties.json` | 4 | SDK include path, forced includes, compiler path |
| `.vscode/cmake-kits.json` | 4 | Compiler paths, env vars for SDK + toolchain |
| `.vscode/launch.json` | 3 | OpenOCD path, SVD file path |

## Installation

1. Copy the `.vscode/` folder into your workspace root (or merge with existing).
2. Copy `.clang-format` into your workspace root.
3. Find-and-replace all `ENTERPATHHERE` with your Pico SDK base path.
4. Open VS Code — it will prompt to install recommended extensions.
5. Select the appropriate CMake kit:
   - **Host GCC (Unit Tests)** — for test development, no SDK needed.
   - **Pico RP2350 (RISC-V)** — for firmware cross-compilation.
