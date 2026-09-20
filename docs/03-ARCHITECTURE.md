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
  1. **Headless compile** via `child_process.execFile("gcc", [file, "-o", out])` —
     `execFile`, not `exec`, so no shell interpolation and no injection surface (Code
     Runner's CVE-2025-65715, confirmed real in doc 02, is exactly the class of bug
     `execFile` avoids). On failure, parse GCC's `file:line:col: error: message`
     format into a `vscode.DiagnosticCollection` (real red squiggles + Problems panel)
     instead of dumping raw stderr. Do not open a terminal on failure — this prevents
     the classic beginner confusion of an old, stale binary re-running after a fresh
     compile error.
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
2. If not found, probe well-known install locations directly (Windows:
   `C:\msys64\ucrt64\bin\gcc.exe`, `C:\msys64\mingw64\bin\gcc.exe` — matches this
   machine's real, confirmed-working setup — `C:\MinGW\bin\gcc.exe`,
   `C:\TDM-GCC-64\bin\gcc.exe`; Ubuntu/WSL: `/usr/bin/gcc`, `/usr/bin/g++`).
3. Check the extension's own `globalStorageUri` for a previously-bootstrapped portable
   compiler.
4. If still nothing: show one dialog with two real options — "download a portable
   compiler automatically" or "point me at your `gcc.exe` manually" (native file
   picker). On Ubuntu/WSL, offer to run `sudo apt install -y build-essential` directly
   in an integrated terminal (confirmed ~159MiB real dependency footprint, per doc 01).

**What the auto-download bootstrap actually fetches (resolved by doc 01):** not a
generic "portable compiler" — specifically a portable MinGW-w64 GCC/G++ bundle (the
extension's primary, C++-capable backend), since TinyCC's C-only limitation (it
rejects `.cpp` files outright, confirmed in doc 01) disqualifies it as the universal
fallback. TinyCC stays available as an explicit opt-in "fast C-only mode" setting
(doc 01's ~10x compile-speed win on this real corpus), not the safety-net default.

This is the mechanism that makes the "4 steps or fewer" target achievable even on a
machine with nothing pre-installed — see doc 06.

## 4. Data flow: Compile & Run

Click "▶ Run" (editor title button or keybinding) → detect/confirm compiler →
`execFile` compile to a temp/adjacent output path → on success, reused terminal runs
the binary with full interactive stdio → on failure, Problems panel populates and
nothing executes.

## 5. Error handling

Scoped deliberately narrow: parse the one well-known GCC/Clang diagnostic line format
into VS Code's native diagnostics API. No attempt at a general problem-matcher
framework, no speculative handling of compiler backends we haven't chosen yet — this
gets revisited once doc 01's backend choice is final, since TinyCC's error format
differs from GCC's and would need its own parser if selected.
