# 06 — Installer & 4-Step Setup Design

**Status:** First draft from Antigravity's research (2026-09-20), reconciled with
doc 07's Marketplace-vs-webpage tension.

## Target student journey (the 4 steps, as designed)

1. **Install the extension** — via Marketplace search-and-click (3 sub-steps but one
   mental "step" for the student) or a one-click `vscode:extension/...` webpage link
   (see doc 07 — needs hands-on verification before we rely on it).
2. **Open/create a `.c` file** — nothing extension-specific here.
3. **Click "▶ Run C/C++"** (editor title button, or a keybinding) — if a compiler is
   already detected on the machine, this goes straight to compiling.
4. **See output / provide input** — the integrated terminal opens automatically,
   handles `scanf`/`cin` natively, shows results.

**Escape hatch built into step 3, not counted as a 5th step for most students:** if no
compiler is detected at all, step 3 triggers a single dialog offering an automatic,
no-admin-rights portable compiler download (extracted into the extension's own storage
folder) or a manual "point me at gcc.exe" file picker. For students who already have
MinGW installed (true for anyone who's used the current class setup, including the
owner), this branch never fires — detection succeeds silently and step 3 goes straight
to compiling.

## What counts as a "step"

One user-initiated action (a click, a keypress, or typing a search term) that the
student must consciously perform. Passive things the extension does on its own
(detection, silent config generation) don't count against the total — this keeps the
step-count honest rather than fudged by moving work into "invisible" steps that are
still really the student doing something.

## Resolved: what the auto-download bootstrap fetches

Doc 01 settled this: GCC/G++ (MinGW-w64) is the primary backend, since it's the only
tested option supporting both C and C++, and it's already installed on this machine
and likely most classmates who followed the same class setup. So the "nothing
installed" bootstrap path needs a portable MinGW-w64 build (not a single tiny `.exe`
like TinyCC, which is C-only and disqualified as the universal fallback) — this is a
real, larger download than originally hoped, and the exact packaged size needs to be
measured once Phase 3 actually builds the bootstrapper, not assumed. TinyCC remains
available as an explicit opt-in fast-mode setting, not the safety-net default.
