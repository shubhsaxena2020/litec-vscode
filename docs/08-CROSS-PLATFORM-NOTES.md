# 08 — Cross-Platform Notes (Windows / Ubuntu / WSL)

**Status:** Backend side resolved via doc 01's documented (not yet hands-on) Ubuntu
research; architecture side from doc 03. Hands-on Linux/WSL testing is still pending
— deferred to Phase 3, using the owner's existing Kali WSL setup.

## Known context

- Primary dev/test machine is Windows, MSYS2 MinGW toolchain (confirmed working,
  hands-on tested against the real coursework corpus — see doc 01).
- The owner already has a Kali WSL setup on this machine (per prior session memory) —
  the real candidate for hands-on Linux-side testing in Phase 3, rather than staying
  documentation-only through to public rollout.

## 1. Backend install differences (Windows vs apt-based Linux) — from doc 01

| | Windows (MinGW-w64, this machine) | Ubuntu (`build-essential`) | Ubuntu (`clang`) |
|---|---|---|---|
| Real/estimated footprint | ~888MB (full MSYS2 mingw64 tree — not compiler-only) | ~159 MiB (real dependency closure) | ~244 MiB (real dependency closure) |
| Verified how | Hands-on, this machine | Documented (Ubuntu 24.04 package metadata) | Documented (Ubuntu 24.04 package metadata) |
| C++ support | Yes (G++) | Yes (G++, part of the same meta-package) | Yes |

Ubuntu's path is actually lighter than Windows' full MSYS2 tree — though that Windows
figure includes far more than just the compiler, so it's not a clean apples-to-apples
comparison. Worth a real, portable-MinGW-only size measurement in Phase 3 rather than
relying on the full-MSYS2 figure for the Windows bootstrap path (doc 06).

## 2. Path handling differences

*(pending real Phase 3 testing — Windows backslash paths with spaces in filenames are
a known real risk given several files in the actual test corpus already have spaces in
their names, e.g. "Area of rectangle in c language.c")*

## 3. Known edge cases

- **PowerShell 5.1 vs 7**: `&&` command chaining only works in PowerShell 7+; the
  extension's terminal commands must not rely on `&&` if targeting a default Windows
  10/11 PowerShell 5.1 environment (flagged by Antigravity's research, doc 02/03 —
  not yet independently hands-on verified, but this is a well-known, easily-checked
  PowerShell version fact, low risk to trust here).
- **TinyCC's exit-code difference** (doc 01) for C programs missing an explicit
  `return 0;` at the end of `main` — real, observed, hands-on confirmed. Only relevant
  if/when TinyCC's optional fast-mode ships.
