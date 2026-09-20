# 03 — Technical Architecture

**Status:** First draft from Antigravity's research (2026-09-20), adopted here with
coordinator review. Backend-specific details (which compiler(s) to auto-detect first)
will be finalized once `01-RESEARCH-COMPILER-BACKENDS.md` is complete.

## 1. VS Code extension API approach

- **Activation:** `onLanguage:c`, `onLanguage:cpp`, `onCommand:<runCommandId>` only —
  never `"*"`. This keeps RAM/CPU impact at zero until a student actually opens a C/C++
  file or triggers the run command. A pure-JS extension with no native bindings should
  stay under ~15MB in the Extension Host once active — small next to cpptools'
  confirmed multi-GB failure modes (see doc 02).
- **Execution pattern — rejected options first, so the reasoning is explicit:**
  - A custom Webview panel was considered and rejected: it spawns a dedicated Chromium
    renderer (~120-250MB) and needs `xterm.js` + `node-pty` to support interactive
    input at all. This directly contradicts the "lightweight" goal.
  - `child_process.spawn` straight into an `OutputChannel` was rejected: this is
    exactly Code Runner's documented mistake (doc 02) — `OutputChannel` is read-only,
    so `scanf`/`cin` programs hang with no way to type input. Not viable for
    coursework, where interactive input is the norm.
  - `vscode.tasks` alone was considered: workable, but tends to trigger unwanted
    task-selection popups and complicates the "one click, one file" flow beginners
    need.
- **Chosen pattern — two-phase hybrid:**
  1. **Headless compile** via `child_process.execFile("gcc", [file, "-o", out])` for C,
     `execFile("g++", [file, "-o", out, "-static-libgcc", "-static-libstdc++"])` for
     C++ — `execFile`, not `exec`, so no shell interpolation and no injection surface
     (Code Runner's CVE-2025-65715, confirmed real in doc 02, is exactly the class of
     bug `execFile` avoids). **The `-static-libgcc -static-libstdc++` flags on C++
     builds are required, not optional** — without them, MinGW G++ dynamically links
     `libstdc++-6.dll`/`libgcc_s_seh-1.dll`, and any compiled `.exe` run outside a PATH
     that includes the toolchain's `bin` folder fails with a missing-DLL error (real
     finding from doc 01's adversarial review). On failure, parse GCC's
     `file:line:col: error: message` format into a `vscode.DiagnosticCollection` (real
     red squiggles + Problems panel) instead of dumping raw stderr. Do not open a
     terminal on failure — this prevents the classic beginner confusion of an old,
     stale binary re-running after a fresh compile error.
  2. **Run** in a reused, named integrated terminal (`vscode.window.terminals.find(...)`
     or create one) via `terminal.sendText()` once compilation succeeds. This is the
     only path that gives genuine, native interactive `stdin` for `scanf`/`cin`,
     `Ctrl+C` interrupt for infinite loops, and no extra process overhead.

## 2. Components

```
src/
  extension.ts        # activation, command + menu/keybinding registration
  compiler/
    detector.ts        # locates a usable compiler on Windows / Ubuntu / WSL
    diagnostics.ts      # GCC stderr -> VS Code diagnostics
    executor.ts         # the two-phase compile-then-run logic
  util/
    platform.ts         # OS detection, shell-safe path handling
    bootstrapper.ts      # optional: fetch a portable compiler if none is found
```

## 3. Cross-platform backend detection/bootstrap

Never ask the student to hand-edit JSON or touch System Environment Variables. On
"Run":

1. Check `PATH` (`where gcc`/`where g++` on Windows / `which gcc`/`which g++` on
   Ubuntu/WSL) — resolved as primary backend per doc 01.
2. If not found, probe well-known install locations directly. **On Windows, check
   `C:\msys64\ucrt64\bin\gcc.exe` before `C:\msys64\mingw64\bin\gcc.exe`** (order
   matters — doc 01's review found real UCRT-vs-MSVCRT `printf` format-specifier
   fragmentation between the two; preferring `ucrt64` when both exist avoids handing
   some students a runtime with weaker C99 `printf` support than others), then
   `C:\MinGW\bin\gcc.exe`, `C:\TDM-GCC-64\bin\gcc.exe`; Ubuntu/WSL: `/usr/bin/gcc`,
   `/usr/bin/g++`.
3. Check the extension's own `globalStorageUri` for a previously-bootstrapped portable
   compiler.
4. If still nothing: show one dialog with two real options — "download a portable
   compiler automatically" or "point me at your `gcc.exe` manually" (native file
   picker). On Ubuntu/WSL, offer to run `sudo apt install -y build-essential` directly
   in an integrated terminal (confirmed ~159MiB real dependency footprint, per doc 01).

**What the auto-download bootstrap actually fetches (resolved by doc 01, revised after
adversarial review):** a portable MinGW-w64 GCC/G++ bundle — the extension's sole
backend. TinyCC was reconsidered and dropped entirely (not kept as an optional fast
mode): its batch-level ~10x speedup doesn't survive contact with real single-file usage
(~175ms vs ~18ms, both under the ~100-200ms human-perceptible-delay threshold), it has
a real C99 conformance bug (exits with the wrong code on valid student code missing an
explicit `return 0;`), and it can't compile C++ at all. One compiler, one diagnostic
parser, no student-facing toolchain switch to get confused by.

This is the mechanism that makes the "4 steps or fewer" target achievable even on a
machine with nothing pre-installed — see doc 06.

## 4. Data flow: Compile & Run

Click "▶ Run" (editor title button or keybinding) → detect/confirm compiler →
`execFile` compile to a temp/adjacent output path → on success, reused terminal runs
the binary with full interactive stdio → on failure, Problems panel populates and
nothing executes.

## 5a. Unsolved problems found by adversarial review — must be resolved before implementation

A Codex adversarial review (2026-09-20, full log at
`research/logs/codex_review_of_antigravity_docs.log`) found the two-phase design above
is not production-safe as originally specified. These are real flaws, independently
plausible and grounded in cited VS Code/Node behavior — not stylistic nitpicks:

1. **Race condition: a second Run can misdeliver its command as program input.**
   `terminal.sendText()` writes into the terminal's underlying shell/pty. If the
   currently running program is waiting at a `scanf`/`cin` prompt, that shell is not
   listening — a second Run's command text gets typed into the *waiting program* as
   stdin, not executed by the shell. **Required fix, not optional polish:** the
   extension must track one active run per file, refuse (or explicitly kill) a second
   Run while one is active, rather than blindly reusing the terminal.
2. **`execFile` only protects the compile phase, not execution.** The original design
   implied "no shell injection" as a blanket property; that's only true for the
   compile step. The run step still goes through `terminal.sendText()`, which passes a
   string through whatever shell the terminal uses (PowerShell, cmd.exe, Git Bash,
   WSL) — and those don't share one universally safe quoting scheme for paths
   containing spaces, `&`, `$`, backticks, or parentheses (several real filenames in
   the actual test corpus already have spaces). **Needs either shell-specific quoting
   per detected shell, or — cleaner — a custom VS Code pseudoterminal that spawns the
   compiled executable directly without going through a shell at all.** This is
   unresolved design work for Phase 1, not something to gloss over.
3. **Unsaved-buffer / stale-version mismatch.** `execFile` compiles the file on disk,
   not the editor's in-memory buffer. Without an explicit policy, a student can be
   looking at unsaved edits while the compiler builds the last-saved version, or see
   diagnostics that belong to an older version of the file. **Required: either
   save-before-compile, or copy an immutable snapshot to a per-run temp directory —
   plus a document-version token so stale diagnostics from a superseded compile are
   discarded, never applied to newer text.**
4. **`gcc` vs `g++` driver, precisely.** `gcc file.cpp` can compile C++ syntax, but
   correct C++ standard-library linking normally requires the `g++` driver — the
   extension must dispatch on file extension to the correct driver, not just "gcc for
   both."

**Design invariant list, required before this architecture ships:** one active run per
file; explicit cancel/terminate of a previous run before starting a new one; an
immutable source snapshot per compile; a unique output path per run; no stale
diagnostics applied to newer text; explicit behavior for dirty/unsaved and untitled
files; and an explicit support matrix for local/WSL/remote environment mismatches
(doc 08) rather than treating "Windows / Ubuntu / WSL" as one uniform case.

## 5. Error handling

Scoped deliberately narrow: parse the one well-known GCC diagnostic line format
(`file:line:col: error/warning: message`) into VS Code's native diagnostics API. No
attempt at a general problem-matcher framework, and — after doc 01's revised
recommendation dropped TinyCC entirely — no need for a second parser for a different
compiler's error format either. One backend, one diagnostic format.
