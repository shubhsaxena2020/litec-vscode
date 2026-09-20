# 00 — Master Plan

**Status:** Draft skeleton — awaiting delegated research (Codex: backend benchmarks; Antigravity: extension/ecosystem research) before this is filled in with verified content.

## What this project is

A new, minimal VS Code extension ("LiteC", working name) for compiling and running C
and C++ code, built to replace the official Microsoft C/C++ extension (`cpptools`) for
students who don't need — and are being hurt by — its full IntelliSense/language-server
stack. Target user: a first-year CS student (BCA CSE, PSIT Kanpur, ~2 months into
learning C) on a personal Windows laptop, with the extension also expected to work on
Ubuntu/Linux/WSL.

## Explicit non-goals

- Not writing a C compiler from scratch (evaluated and rejected — see decision log below).
- Not trying to match cpptools feature-for-feature (no full IntelliSense/refactoring by
  default). Lightness is the point, not parity.
- Not publishing publicly yet — personal dogfooding for ~1 week first, per the owner's
  explicit plan, before any classmate-facing rollout.

## Decision log

- **2026-09-20** — Considered writing a from-scratch C compiler; rejected as a
  multi-month-to-multi-year undertaking incompatible with a 1-week personal test
  timeline. Decided instead to select the lightest existing compiler backend and build
  a minimal extension around it.
- **2026-09-20** — Confirmed scope includes Ubuntu/Linux (not just Windows) — the
  extension needs to detect/bootstrap a compiler backend cross-platform.
- **2026-09-20** — Backend decision (doc 01, hands-on tested against the real
  coursework corpus): **MinGW-w64 GCC/G++ is the primary backend** (only tested option
  supporting both C and C++, already installed on this machine, 26/27 real files
  compiled correctly). TinyCC kept as an optional C-only fast mode (~10x faster on this
  corpus, but rejects `.cpp` files outright — disqualifying as the default). Zig cc and
  Clang/LLVM researched but not selected — real Windows footprints of 93-96MiB and
  434.5-822MB respectively worked against the "lightest possible" goal without a
  strong enough offsetting advantage for this audience.
- **2026-09-20** — Extension architecture decision (doc 03): two-phase hybrid
  execution (headless `execFile` compile with diagnostics, then a reused integrated
  terminal for interactive run) — chosen specifically because it's the only tested
  pattern that supports both real interactive `scanf`/`cin` input AND clean compiler
  diagnostics, unlike every existing competing extension researched (doc 02), each of
  which has a confirmed real flaw in one of those two dimensions.
- **2026-09-20** — Open tension flagged, not yet resolved: the original brief
  described a webpage-hosted download, but research (doc 07) shows raw `.vsix`
  distribution costs 6-7 friction-heavy steps versus Marketplace's 3 — needs a real
  hands-on test of a `vscode:extension/...` deep link before the public rollout design
  is final.
- **2026-09-20** — Second adversarial cross-review (Codex reviewing Antigravity's
  architecture/distribution docs) found a real correctness bug: the original two-phase
  execution design could misdeliver a second Run's command as stdin to an
  already-running program. Doc 03 revised to require one-active-run-per-file as a hard
  invariant. Same review verified the `vscode:extension/...` deep link is real
  (Microsoft's own docs use it) but conditional (needs VS Code already installed and
  its protocol handler registered, differs Windows vs Linux, not always literally one
  click) — kept as a best-effort enhancement with a Marketplace-search fallback, never
  the sole install path. Also caught a time-sensitive fact: Azure DevOps PATs for
  Marketplace publishing retire December 1, 2026 — doc 07's plan now targets Microsoft
  Entra ID-based publishing instead.
- **2026-09-20** — Reversed after adversarial cross-review (doc 01): TinyCC is
  **dropped entirely**, not kept as an optional fast mode. The original recommendation
  over-weighted a batch-throughput benchmark; per-file (the real usage pattern) the
  speed difference is imperceptible, while TinyCC carries a real C99 conformance bug,
  no C++ support, and realistic antivirus-quarantine risk for an unsigned third-party
  binary. GCC/G++ is now the sole backend, decided specifically because a *different*
  delegate reviewing the first delegate's own work caught this — not because two
  delegates agreed.

## Document index

| # | File | Covers |
|---|------|--------|
| 00 | `00-PLAN.md` | This file — index, scope, decisions |
| 01 | `01-RESEARCH-COMPILER-BACKENDS.md` | Hands-on benchmark of GCC/MinGW vs TinyCC vs Zig cc vs Clang/LLVM |
| 02 | `02-RESEARCH-EXTENSION-LANDSCAPE.md` | Competing VS Code extensions, cpptools bloat evidence, licensing |
| 03 | `03-ARCHITECTURE.md` | Technical design of the extension |
| 04 | `04-ROADMAP.md` | Phased plan from backend selection to classmate rollout |
| 05 | `05-TESTING-PLAN.md` | How we validate against the real coursework corpus |
| 06 | `06-INSTALLER-AND-4-STEP-SETUP.md` | The under-4-steps install flow design |
| 07 | `07-PACKAGING-AND-DISTRIBUTION.md` | vsce/.vsix, Marketplace vs OpenVSX vs raw download |
| 08 | `08-CROSS-PLATFORM-NOTES.md` | Windows vs Ubuntu/WSL specifics |
| 09 | `09-RISKS-AND-OPEN-QUESTIONS.md` | Known risks, things needing the owner's decision |
| 10 | `10-WEBSITE-AND-ROLLOUT-PLAN.md` | The eventual public webpage and classmate rollout |

## Current phase

**Phase 0: Research — complete.** Both delegated research tasks (Codex: hands-on
compiler backend benchmarking; Antigravity: extension landscape and architecture
research) returned, were read in full, and had every specific citation independently
re-checked against primary sources (13 GitHub issue numbers verified via `gh issue
view`, 1 CVE verified via NVD) before being written into these docs — 4 of those
citations turned out to be wrong/mismatched and were corrected rather than passed
through (see doc 02). All 11 docs are now filled in except doc 10, which depends on a
still-open item in doc 07 (the Marketplace-vs-webpage install-flow test).

**Next: implementation (Phase 1), pending the owner's review of this research.** Per
the owner's own instruction, code implementation does not start until after this
document set has been reviewed.
