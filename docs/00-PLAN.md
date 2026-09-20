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

**Phase 0: Research.** Two research/benchmark tasks dispatched to Codex and Antigravity
(2026-09-20). This document and its siblings get filled in once those results are
returned, read in full, and verified against primary sources (per this session's
multi-AI-framework quality gates) — not copied in raw.
