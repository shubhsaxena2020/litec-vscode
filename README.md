# LiteC — a genuinely lightweight C/C++ compiler extension for VS Code

**Status:** research and planning phase — not yet implemented.

**Problem:** Microsoft's official C/C++ extension (`ms-vscode.cpptools`) is heavy, glitchy,
and memory-hungry for students who just want to compile and run a simple `.c` file —
its IntelliSense process alone can burn multiple GB of RAM on trivial looping programs,
and setup requires hand-editing `tasks.json` / `c_cpp_properties.json`.

**Goal:** a minimal VS Code extension, wrapping the lightest reliable compiler backend
we can find, that a non-technical first-year CS student can install in 4 steps or fewer
and get a working Compile & Run experience with near-zero RAM overhead.

**Owner's plan:** build it, dogfood it personally on real coursework for ~1 week, then
package it with a download page for classmates at PSIT Kanpur (BCA CSE).

## Docs

See `docs/` — 11 planning documents, numbered `00`–`10`. Start at `docs/00-PLAN.md`.

## Test corpus

Real, already-written C/C++ coursework files live at `C:\Users\shubh\c language` —
used as the actual test corpus for backend benchmarking and extension testing,
not synthetic examples.
