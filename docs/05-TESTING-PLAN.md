# 05 — Testing Plan

**Status:** DRAFT — this one doesn't depend on delegate research, so it's sketched now
and refined once the backend and architecture are settled.

## Test corpus

The real files in `C:\Users\shubh\c language` — actual coursework, not synthetic
examples. As of 2026-09-20 this is ~30 `.c`/`.cpp` files covering: hello world,
scanf/printf variants, arithmetic (area/volume/interest calculators), conditionals
(even/odd, largest-of-2, calculator), loops (factorial, prime-finding, multiplication
tables), swap/increment-decrement, and a few "rough" scratch files (some 0 bytes —
exclude those).

## What "100% working" actually means here

The owner's original ask used the phrase "100% accurate and 100% working properly
without any problem ever" — that's not an achievable engineering claim for any tool
(no compiler wrapper can guarantee zero failure modes across arbitrary student code
forever). Reframed as a testable target instead: every file in the real test corpus
compiles and produces output byte-identical to the current gcc.exe baseline, and the
extension's own UI never crashes or hangs during that process. This gets tracked as a
pass/fail checklist, not asserted as a marketing claim. Flagged in
`09-RISKS-AND-OPEN-QUESTIONS.md` too.

## Test passes

1. **Backend correctness** — for the chosen backend, compile every real corpus file,
   diff runtime output against the current gcc baseline where the program is
   deterministic (most of these are).
2. **Extension functionality** — Compile & Run command on each corpus file, from a
   clean VS Code profile (no other extensions), confirm output panel/terminal shows
   correct results.
3. **Resource use** — measure VS Code + extension host RAM while idle and while
   compiling, compared against the current cpptools baseline on the same machine.
4. **Setup flow** — time and step-count a completely fresh install on a clean user
   profile, confirm it matches the "4 steps or fewer" target.
5. **Cross-platform** — repeat functionality + setup-flow passes on Ubuntu/WSL once
   that environment exists (see `08-CROSS-PLATFORM-NOTES.md`).

## Regression checklist (grows during Phase 4 dogfooding)

Seeded from real findings during Phase 0 research — not hypothetical:

1. **TinyCC exit-code difference** (doc 01, hands-on confirmed): a C program that
   reaches the end of `main` without an explicit `return 0;` gets exit code 0 under
   GCC but 22 under TinyCC, despite identical stdout. Relevant only if/when the
   optional TinyCC fast-mode ships — test explicitly once it does.
2. **File paths containing spaces** — several files in the real test corpus already
   have spaces in their names (e.g. "Area of rectangle in c language.c"). A known
   class of bug in competing extensions (doc 02, `c-cpp-compile-run`'s general
   "doesn't run" reports) even if the specific cited issue didn't confirm the exact
   mechanism — test our own `execFile`-based approach against these exact real
   filenames directly, don't assume `execFile`'s argument-array form (vs a shell
   string) makes this a non-issue without checking.
3. **PowerShell 5.1 vs 7 `&&` chaining** — must not rely on `&&` in any
   terminal-sent command on a default Windows 10/11 PowerShell 5.1 environment.
4. **Stale-binary-runs-after-failed-compile** — the exact bug the two-phase
   architecture (doc 03) is designed to prevent; explicitly test that a broken
   recompile never silently re-runs the last good binary.
