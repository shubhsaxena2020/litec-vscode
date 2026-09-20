# 04 — Roadmap

**Status:** Reconciled from Antigravity's phased draft (2026-09-20) with the owner's
explicit timeline (build → ~1 week personal dogfooding → package → public rollout).
Day counts below are Antigravity's estimate for a solo builder working reasonably
fast — treat as a planning aid, not a commitment, and adjust once Phase 1 is actually
underway.

## Phase 0 — Research (this phase, in progress)

Backend benchmarking (doc 01, pending Codex) + extension/ecosystem research (doc 02,
done and verified) + architecture draft (doc 03, done). Exit criteria: all 11 docs
filled in and reviewed by the owner.

## Phase 1 — Core engine (~Days 1-4)

Minimal TypeScript + esbuild scaffold, two-phase compile-then-run pipeline
(`execFile` compile, reused-terminal execution), targeting Windows first since that's
the owner's primary environment and test corpus location.

## Phase 2 — Diagnostics & UI (~Days 5-8)

GCC/Clang stderr parsed into real `DiagnosticCollection` entries (inline squiggles +
Problems panel), editor-title run button, a keybinding (candidate: F6).

## Phase 3 — Zero-config detection & bootstrap (~Days 9-12)

`detector.ts` (PATH check → well-known paths → extension storage → bootstrap dialog),
per the hierarchy in doc 03. Cross-platform: Windows first, then Ubuntu/WSL — the
owner's existing Kali WSL setup (per prior session context) is the natural place to do
real hands-on Linux-side testing here rather than staying documentation-only.

## Phase 4 — Personal dogfooding (~Days 13-19, ≈1 week — matches the owner's plan)

Real daily use as the primary tool for actual PSIT coursework, using the real files in
`C:\Users\shubh\c language` as living test cases plus new coursework as it's assigned.
Specific edge cases to deliberately exercise (from Antigravity's research): file paths
with spaces (a real risk — several files in the current folder already have spaces in
their names), multiple consecutive `scanf` calls, `Ctrl+C` on an infinite loop, and a
plain Windows PowerShell 5.1 environment (confirm no `&&`-related crashes, since `&&`
chaining only works in PowerShell 7+). Every bug found gets logged into
`05-TESTING-PLAN.md`'s regression checklist, not fixed ad hoc and forgotten.

## Phase 5 — Packaging & rollout (~Days 20-22, only after Phase 4 is genuinely clean)

Marketplace publish (primary path) + raw `.vsix` fallback for offline lab machines
(see doc 07), plus the student-facing webpage and setup instructions (doc 10). This
phase does not start until the owner has explicitly signed off on Phase 4's results —
the owner's own stated plan was "test it for 1 week, then if it's good, deploy."
