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

Doc 01 settled this, then revised it after adversarial review: GCC/G++ (MinGW-w64) is
the sole backend — TinyCC was reconsidered and dropped entirely, not kept even as an
optional mode (real C99 conformance bug, C++ incompatibility, imperceptible real-world
speed benefit at single-file granularity). So the "nothing installed" bootstrap path
needs a portable MinGW-w64 build. The adversarial review surfaced real candidates and
rough sizes for this: `w64devkit` (~67MB download, ~500MB extracted, zero
MSYS2/registry overhead) or `winlibs` (~67-274MB depending on archive format,
~650MB extracted) — both need a real hands-on install-and-measure pass in Phase 3, not
just the sizes as reported by a delegate's research.

**Legal constraint on this bootstrap, not just a technical one:** GCC/binutils/GDB are
GPLv3. Redistributing their binaries ourselves (bundling in the `.vsix`, hosting a zip
on our own site) triggers GPLv3's source-availability obligations. **The bootstrapper
must fetch directly from the upstream project's own release host** (e.g.
`skeeto/w64devkit`'s or `brechtsanders/winlibs_mingw`'s GitHub releases), never
re-host a copy as a LiteC-owned asset.
