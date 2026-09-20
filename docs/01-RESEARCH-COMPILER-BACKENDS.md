# 01 — Compiler Backend Research

**Status:** PENDING — awaiting Codex hands-on benchmark results (dispatched 2026-09-20,
log at `research/logs/codex_backend_research.log`). Nothing below is filled in until
those results are read in full and independently spot-checked (per QUALITY_GATES:
re-derive at least one number from a primary source, don't just copy the delegate's
restatement).

## Baseline (verified locally, 2026-09-20)

- Current backend: MinGW-w64 `gcc.exe` (MSYS2), version 16.1.0, at
  `C:\msys64\mingw64\bin\gcc.exe`.
- Real local test: `gcc "prime number finding.c" -o baseline_test.exe` — wall time
  1.898s, output binary 467,470 bytes. (Directly run and observed this session, not
  delegate-reported.)

## 1. Confirmed MinGW GCC baseline across the real corpus

*(pending)*

## 2. TinyCC (tcc) hands-on comparison

*(pending)*

## 3. Zig cc hands-on comparison (or documented-only, if download too slow)

*(pending)*

## 4. Clang/LLVM on Windows — documented comparison

*(pending)*

## 5. Ubuntu/Linux backend options — documented comparison

*(pending)*

## 6. Recommendation

*(pending — must state confidence level and what, if anything, remains unverified)*
