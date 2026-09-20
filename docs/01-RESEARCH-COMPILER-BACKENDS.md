# 01 — Compiler Backend Research

**Status:** Complete, and revised after an adversarial cross-review. Sources: Codex's
original hands-on benchmark pass (2026-09-20, full log at
`research/logs/codex_backend_research.log`), then an adversarial review of that
document by Antigravity (a different tool, per this session's review-routing rule —
full log at `research/logs/antigravity_review_of_codex_doc.log`). Several of the
review's findings were independently re-checked by the coordinator before being
accepted — see inline notes. This version supersedes the first draft; corrections are
called out explicitly rather than silently merged in.

## Baseline note — a real discrepancy, worth recording

This session's own first manual timing (`gcc "prime number finding.c"` → 1.898s) was
**not reproduced** by Codex's repeated hands-on runs (0.21–0.25s), nor by the
coordinator's own independent re-run of the full batch. Output binary size matched
exactly (467,470 bytes) every time. Steady-state GCC compile time for a simple file on
this machine is **~0.2s, not ~1.9s** — the first run's number likely included one-time
OS/filesystem/antivirus warm-up cost.

## 1. MinGW GCC — confirmed baseline across the real corpus

**Independently re-verified twice**: once by Codex's hands-on batch, once by the
coordinator re-running the exact same batch directly. Both runs agree exactly.

- 27 non-empty `.c` files in `C:\Users\shubh\c language`, 1 genuine 0-byte file
  correctly skipped.
- **26 of 27 succeed. The 1 failure (`swaping of 2 numbers.c`) is a real syntax error**
  (`else` without a matching `if`) at the same line in both independent runs — not a
  compiler problem.
- Whole-batch time: ~4.77s for 27 files (~175ms average per file, consistent across
  both runs).
- G++ compiled the one real `.cpp` file successfully (418ms, 467,484 bytes).

## 2. TinyCC (tcc) — hands-on comparison, corrected after review

TinyCC 0.9.27 (Windows x86_64), from a third-party archived release (upstream TinyCC
currently ships no official packaged Windows binaries — itself a real supply-chain
consideration, see risk list below).

- Download 478.1 KiB compressed, ~1.63 MiB extracted.
- Whole-batch compile time: 0.478s for the same 27 files, ~10x faster than GCC by
  batch throughput.
- Output binaries dramatically smaller (~2.4KB average vs GCC's ~422KB average).
- Same one file failed for the same underlying syntax-error reason.
- Correctness spot-checks (hello-world, addition, increment/decrement, a live
  `scanf`-based multiplication test) all matched GCC's output.
- **Correction (adversarial review, independently confirmed correct):** the original
  draft called TinyCC's exit-code-22 result on `prime number finding.c` (input `17`)
  "undefined behavior in the source" and declined to call it a bug. **That's factually
  wrong.** C99 §5.1.2.2.3 (carried through C11 and C17) explicitly defines falling off
  the closing `}` of `main` as equivalent to `return 0;` — it is well-defined, not
  undefined. `prime number finding.c`'s last statement is a `printf` call whose return
  value (22, the character count) was correct, and GCC correctly discards it and exits
  0 per the standard. TinyCC's exit code of 22 instead of 0 means **TinyCC failed to
  emit the implicit `return 0;` the standard requires — a real conformance bug**, not
  an artifact of undefined student code. This matters concretely: any future
  auto-grading or exit-code-checking tooling would see spurious failures on
  standards-conformant student code under TinyCC.
- **Disqualifying gap, unchanged: TinyCC rejects `.cpp` files outright**
  (`error: unrecognized file type`) — C-only, never a C++ option.

## 3. Zig cc — not hands-on tested; comparison corrected after review

Not installed (large download, skipped by design). Official Zig downloads page:
Windows x86_64 archive 93–96 MiB depending on version.

**Correction (adversarial review, logically sound, accepted):** the original draft
compared Zig's size unfavorably against TinyCC's 1.63 MiB and concluded Zig wasn't
worth it. That comparison is the wrong one — TinyCC is already disqualified from
fallback duty by its C-only limitation (section 2), so the real comparison for a
"bundle this if nothing is installed" fallback is **Zig cc vs. a portable MinGW-w64
distribution** (both support C and C++), not Zig vs. TinyCC. On that comparison Zig
(93–96 MiB, single self-contained executable, built-in Clang diagnostics) is
competitive with, not obviously worse than, a portable MinGW build — see section 6 for
the corrected size estimate of that alternative. **Still not hands-on tested by either
delegate; if the portable-MinGW bootstrap path in doc 06 needs real numbers before
Phase 3, a direct hands-on comparison of the two is worth doing then, not assumed now.**

## 4. Clang/LLVM on Windows — documented comparison only

Unchanged from the original pass: not installed (Windows installer ~434.5MB, full
archive ~822MB, confirmed against the official LLVM 22.1.7 release page). No universal
compile-speed winner vs GCC. Mature C17/C++17 support on both. **Documented only.**

## 5. Ubuntu/Linux backend options — corrected after review

**Correction, independently spot-checked by the coordinator (confirmed the qualitative
claim directly via `ls`/`pacman` on this machine):** the original draft's comparison of
an ~888MB full MSYS2 `mingw64` tree against Ubuntu's ~159MiB `build-essential` closure
is **not a fair comparison** — the coordinator directly confirmed that tree contains a
full Python 3.14 interpreter (`python3.14.exe`, `libpython3.14.dll`) and OpenSSL
(`libcrypto-3-x64.dll`, `libssl-3-x64.dll`, `openssl.exe`), pulled in as dependencies
of GDB's scripting engine — none of that is the compiler itself. The review's more
precise package-closure breakdown (GCC/G++ dependency closure ~67.6MiB download /
~483.7MiB installed, versus ~322MiB of Python/OpenSSL/GDB/Tcl-Tk bloat in the full
tree) was not independently re-measured byte-for-byte by the coordinator, but the
qualitative finding it rests on — that the bloat is real and attributable to
non-compiler packages — is confirmed directly. **Take the exact MiB figures as
delegate-reported and directionally trustworthy, not independently re-verified to the
byte.**

Corrected comparison: **Windows MinGW-w64 GCC/G++ (~67.6MiB download / ~484MiB
installed, per the review) vs. Ubuntu `build-essential` (~45-50MiB download / ~159MiB
installed, per the review)** — roughly 1.3-1.5x, not the ~5.5x the original
uncorrected comparison implied. Ubuntu is still somewhat lighter, but the gap is much
smaller than first reported.

**Nine independently verified real GitHub issues** (6 in doc 02, 3 here — #4119,
#5574, #13205) document cpptools memory/CPU problems, including one exact quote match
("memory consumption of cpptools is fairly high - around 7GB is common," verified
against issue #5574's real body text).

## 6. Recommendation — revised after adversarial review

**Primary: MinGW-w64 GCC/G++ (already installed on this machine) — unchanged, still
the right call.** Only tested option supporting both C and C++, proven reliable on the
real corpus (26/27 real files correct, the one failure a genuine source bug), already
present on this machine and likely most classmates following the same class setup,
mature C17/C++17 support.

**Reversed: TinyCC is dropped, not kept as an optional "fast mode."** The original
recommendation weighted TinyCC's ~10x *batch* speedup; the adversarial review correctly
pointed out that a student compiles **one file at a time**, where the real difference
is ~175ms (GCC) vs ~18ms (TinyCC) — both comfortably under the ~100-200ms threshold
where a delay becomes humanly perceptible. Against that near-zero practical UX gain,
keeping TinyCC costs: a second diagnostic-parser format to build and maintain (its
error format differs from GCC's), a real C99 conformance bug (section 2) that would
produce spurious exit-code failures, realistic Windows-antivirus quarantine risk for an
unsigned third-party-archived binary, and predictable student confusion the moment a
C++ file hits TinyCC's hard C-only wall. **Verdict: not worth it.** If a genuine demand
for a faster mode surfaces during Phase 4 dogfooding, revisit then with real evidence
from actual use, rather than building it speculatively now.

**Not selected: Zig cc and Clang/LLVM** — unchanged conclusion, but see section 3's
corrected reasoning: Zig wasn't rejected for being worse than TinyCC (wrong
comparison), it just isn't clearly better than a portable MinGW-w64 build for the
bootstrap-fallback role, and neither has been hands-on tested yet.

## New risks surfaced by the adversarial review — feed into doc 03/06/09

1. **`libstdc++-6.dll` / `libgcc_s_seh-1.dll` missing-DLL failure.** MinGW G++ links
   these dynamically by default; a compiled `.exe` run outside a PATH that includes
   `mingw64\bin` (e.g. shared with a friend, or run from File Explorer on a machine
   without the toolchain) fails with "the code execution cannot proceed because
   libstdc++-6.dll was not found." **Fix: the compile command must pass
   `-static-libgcc -static-libstdc++` for C++ builds.** This is a real, well-known
   MinGW distribution characteristic — accepted without further verification.
2. **MSVCRT vs UCRT fragmentation.** Modern MinGW-w64 ships two divergent C runtimes;
   under the older MSVCRT (default in this machine's `mingw64` install), some C99
   `printf` format specifiers (`%zu`, `%lld`) aren't supported without
   `-D__USE_MINGW_ANSI_STDIO=1` and print garbage instead. **Fix: the detector in doc
   03 should prefer `ucrt64` over `mingw64` when both are present**, and/or always pass
   that define. A real, well-known MinGW characteristic — accepted without further
   verification.
3. **GPLv3 redistribution obligation for any bundled/bootstrapped compiler.** GCC,
   binutils, and GDB are GPLv3. The GCC Runtime Library Exception covers *compiling and
   distributing student code* freely, but **redistributing the GCC binaries
   themselves** (e.g. hosting a `.zip` on our own site, or bundling into the `.vsix`)
   would trigger GPLv3's source-availability obligations for the whole toolchain and
   its dependencies. **Safe pattern: the bootstrap downloader in doc 06 must fetch
   directly from upstream release hosts (e.g. `skeeto/w64devkit` or
   `brechtsanders/winlibs_mingw` GitHub releases), never re-host GCC binaries as our
   own project asset.** This is standard, well-understood GPL reasoning — accepted
   without further external verification, but flagged as a real legal consideration
   before Phase 5's public rollout, not just a style note.
