# 09 — Risks & Open Questions

**Status:** Initial pass drafted now (doesn't require delegate research); will grow as
research and dogfooding surface more.

## Risks identified so far

1. **"100% working, without any problem ever" is not an achievable engineering
   promise.** Reframed in `05-TESTING-PLAN.md` into a concrete, testable pass/fail
   target instead of a marketing claim. Worth surfacing to the owner explicitly so
   expectations for the classmate-facing version are set correctly.
2. **Antivirus / Windows Defender false positives on a bundled compiler executable.**
   Unsigned or unfamiliar compiler binaries (especially a portable TinyCC build) can
   get flagged or quarantined on college/shared computers. Needs a concrete mitigation
   (code signing, SmartScreen reputation building, or clear allow-listing
   instructions) before classmate rollout — not before personal dogfooding.
3. **College/lab computers may be locked down** (no admin rights, restricted software
   install policies). If classmates are expected to use this on college machines
   rather than personal laptops, the "4 step" install may not be achievable there
   regardless of how light the extension is. Needs the owner's input on whether the
   target environment is personal laptops, college lab machines, or both.
4. **Licensing of the bundled/recommended compiler.** GCC is GPL, TinyCC is LGPL,
   Clang/LLVM is Apache 2.0/NCSA — redistributing a compiler binary inside or alongside
   our extension needs the correct license notice/attribution. Not a blocker, but must
   be handled correctly before public distribution, not skipped.
5. **Correlated failure risk from research delegation.** Per this session's own
   multi-AI-framework quality gates, any claim two delegates happen to agree on still
   needs a primary-source check — agreement isn't independent confirmation if both are
   restating the same secondary source.

## Open questions for the owner

1. Is the target environment for classmates personal laptops, PSIT lab machines, or
   both? (Affects risk #3 and the install design directly.)
2. Is a from-scratch compiler genuinely off the table for good, or is this extension
   meant as a stopgap while a "real" compiler project happens later on a longer
   timeline? (Confirmed in this session as: existing-backend approach, not from
   scratch — recorded here so it isn't silently re-litigated later.)
3. Working name is "LiteC" — placeholder, not confirmed with the owner yet.
4. **Marketplace vs. webpage-hosted install (see doc 07 for the full comparison).**
   The original brief described hosting the download/setup on a webpage, which points
   toward a raw `.vsix` — but that path is 6-7 friction-heavy steps including a
   browser security warning, while Marketplace publishing gets to 3 clean steps. A
   `vscode:extension/...` deep link from the webpage might reconcile both, but that
   needs a real hands-on test (not yet done) before being relied on for the public
   rollout. Needs the owner's call once that test happens.
