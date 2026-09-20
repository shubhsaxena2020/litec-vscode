# 01 — Compiler Backend Research

**Status:** Complete. Source: Codex hands-on benchmark pass (2026-09-20, full log at
`research/logs/codex_backend_research.log`), independently spot-checked (the three
cited cpptools issue numbers in section 5 were re-verified directly via `gh issue view`
— all three are real and match the claimed content, including the specific "~7GB"
figure quoted from issue #5574's actual body text).

## Baseline note — a real discrepancy, worth recording

This session's own first manual timing (`gcc "prime number finding.c"` → 1.898s) was
**not reproduced** by Codex's repeated hands-on runs, which measured 0.21–0.25s for
the same file with the same compiler. The output binary size matched exactly
(467,470 bytes) both times, so this isn't a different compiler — most likely the first
run's 1.898s included one-time OS/filesystem/antivirus warm-up cost that didn't recur
on subsequent runs. **Actual steady-state GCC compile time for a simple file on this
machine is closer to ~0.2s, not ~1.9s** — corrected here rather than carrying the
inflated number forward.

## 1. MinGW GCC — confirmed baseline across the real corpus

Compiled all 27 non-empty `.c` files in `C:\Users\shubh\c language` (the 28th, `Q3 sum
and diff of two no.c`, is a genuine 0-byte file, correctly skipped) plus the one real
`.cpp` file.

- **26 of 27 succeeded.** The one failure (`swaping of 2 numbers.c`) is a real syntax
  error in that file (`else` without a matching `if`) — not a compiler problem.
- Whole-batch time: **4.77 seconds for 27 files** (~175ms average per file).
- G++ compiled the one `.cpp` file successfully in 418ms, 467,484-byte output.
- Total output size for all successful compiles: 10,976,376 bytes (~422KB average per
  binary — consistent with MinGW statically linking parts of its runtime).

## 2. TinyCC (tcc) — hands-on comparison

TinyCC 0.9.27 (Windows x86_64), from a third-party archived release since upstream
TinyCC currently ships no official packaged Windows binaries.

- Download: 478.1 KiB compressed, ~1.63 MiB extracted. **Roughly 550x smaller on disk
  than the ~888MB MSYS2 MinGW64 tree** (though that MSYS2 figure includes far more
  than just the compiler — not an apples-to-apples "compiler only" comparison).
- Whole-batch compile time: **0.478 seconds for the same 27 files — about 10x faster
  than GCC's 4.77s.**
- Output binaries were dramatically smaller: 62,976 bytes total across all 26
  successful compiles (~2.4KB average, vs GCC's ~422KB average) — a real, verified
  difference, not a rounding artifact.
- Same one file failed for the same underlying syntax-error reason.
- **Correctness spot-checks passed**: hello-world, addition, increment/decrement,
  multiplication table, and scanf-based programs all produced output matching GCC's,
  including one live-input test (`C language scanf program.c` with input `6 7` → both
  compilers' binaries printed `42`).
- **One real reliability gap found**: `prime number finding.c` (input `17`) printed the
  correct result under both compilers, but GCC's binary exited with code 0 while TCC's
  exited with code 22. The source reaches the end of `main` without an explicit
  `return 0;` — Codex correctly declined to call this a confirmed TCC bug (it's
  undefined behavior in the source), but flagged it as a real observed compatibility
  difference worth knowing about, since student code at this level very often omits
  the final `return 0;`.
- **Disqualifying gap: TinyCC rejected the real `.cpp` file outright** —
  `error: unrecognized file type`. TinyCC only supports C (ANSI C, most of C99, GNU C
  extensions), never C++.

## 3. Zig cc — not hands-on tested (by design)

Not installed or tested, per the task's own instruction to skip hands-on testing if
the download is large. Confirmed via the official Zig downloads page: the Windows
x86_64 archive is 93–96 MiB depending on version — self-contained and portable, but
far larger than TinyCC and not a good fit for a "lightest possible" bundled fallback.
**Documented only, not verified hands-on.**

## 4. Clang/LLVM on Windows — documented comparison only

Not installed, by design (too large for this research pass's time/disk budget).
Confirmed via the official LLVM 22.1.7 release page: the Windows installer alone is
~434.5MB, the full `clang+llvm` archive ~822MB. Compile-speed-versus-GCC has no
universal answer (depends on optimization level, source structure, standard-library
headers, and more) — Codex correctly declined to assert a winner without a controlled
benchmark. Both GCC and Clang have mature, well-documented C17/C++17 support.
**Documented only, not verified hands-on.**

## 5. Ubuntu/Linux backend options — documented comparison only

No live Ubuntu box was used for this pass (the owner's Kali WSL setup is a real
candidate for hands-on Linux testing in Phase 2, per doc 04). From real Ubuntu 24.04
package metadata:

- `build-essential` (GCC path): the meta-package itself is tiny (~18KB), but its real
  dependency closure (gcc-13, g++-13, libstdc++-13-dev, libc6-dev, make, dpkg-dev)
  totals **~159 MiB**.
- `clang` via apt: **~244 MiB** for the equivalent dependency closure (libclang-cpp18
  and libllvm18 dominate this).
- No evidence found of an always-running indexing/memory problem in either compiler
  itself (unlike cpptools' background language-server processes) — command-line GCC
  and Clang compiles are short-lived processes, not resident services. Three more real
  cpptools memory-bloat issues were found and independently verified: **#4119**
  ("Reset memory usage of IntelliSense server when reaches certain size"), **#5574**
  ("cpptools takes hours of CPU time per day..." — its body specifically states
  "memory consumption of cpptools is fairly high - around 7GB is common," verified
  directly against the real issue text), and **#13205** ("excessive memory usage in
  IntelliSense..."). Combined with doc 02's six issues, that's **nine independently
  verified real GitHub issues** documenting cpptools memory/CPU problems.

## 6. Recommendation — GCC/G++ as primary backend

**Primary: MinGW-w64 GCC/G++ (already installed on this machine).** Reasoning, in
order of weight:

1. **Only tested option that supports both C and C++.** TinyCC flatly rejects `.cpp`
   files — disqualifying for a "C and C++" extension regardless of its speed/size wins.
2. **Proven reliable on the actual corpus**: 26/27 real student files compiled
   correctly; the one failure was a genuine source bug, not a compiler limitation.
3. **Zero-install path for this machine and likely most classmates**: already present,
   nothing new to bundle or download for the common case.
4. **Mature C17/C++17 support**, more than sufficient for first-year coursework.
5. **Avoids TinyCC's real compatibility gap** (the exit-code difference above) and its
   weaker packaging story (no official Windows releases upstream).

**Kept as an optional "fast mode": TinyCC**, for explicitly C-only builds where a
student wants near-instant compiles (0.478s vs 4.77s for the full corpus) and doesn't
need C++ — this is a genuine, verified trade-off worth exposing as a setting rather
than discarding TinyCC's real advantages outright.

**Not selected for now: Zig cc and Clang/LLVM** — both are credible compilers with
real strengths, but their Windows footprint (93–96 MiB and 434.5–822 MB respectively)
works against the "lightest possible" goal without a strong enough offsetting
advantage over already-installed GCC for this specific audience and use case. Revisit
if Phase 4 dogfooding surfaces a concrete GCC limitation neither of these tested
options would also have.

**Extension design implication (feeds doc 03):** the extension's compiler-detection
logic should look for GCC/G++ first (already covers this machine and most classmates
who followed the same class setup instructions), and only fall back to a
guided-install flow if neither is found — not treat "download and bundle a compiler"
as the default first path.
