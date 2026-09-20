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
4. **Licensing of the bundled/recommended compiler — sharpened after doc 01's
   adversarial review.** GCC/binutils/GDB are GPLv3. The GCC Runtime Library Exception
   covers compiling and distributing *student code* freely, but redistributing the GCC
   *binaries themselves* (bundling in our `.vsix`, hosting our own zip) would trigger
   GPLv3's source-availability obligations for the whole toolchain and its
   dependencies. **Concrete mitigation, not just a notice:** the Phase 3 bootstrapper
   must fetch the portable compiler directly from its upstream project's own release
   host (e.g. `skeeto/w64devkit` or `brechtsanders/winlibs_mingw` on GitHub), never
   re-host a copy as our own asset. This is now a real implementation constraint on
   doc 06, not just a documentation task.
5. **Correlated failure risk from research delegation.** Per this session's own
   multi-AI-framework quality gates, any claim two delegates happen to agree on still
   needs a primary-source check — agreement isn't independent confirmation if both are
   restating the same secondary source. (Concretely useful here: the first research
   pass got one real thing wrong — see doc 01 — and it was an adversarial review from
   a *different* delegate, not agreement between two, that caught it.)
6. **Missing-DLL failure for compiled C++ programs** (doc 01/03) — MinGW G++ links
   `libstdc++-6.dll`/`libgcc_s_seh-1.dll` dynamically by default; a student's compiled
   `.exe` fails outside a PATH containing the toolchain unless the extension always
   passes `-static-libgcc -static-libstdc++`. Addressed in doc 03's compile command
   design — flagged here so it isn't quietly dropped during implementation.
7. **UCRT vs MSVCRT runtime fragmentation** (doc 01/03) — some C99 `printf` format
   specifiers behave differently between MinGW's two runtime variants. Addressed by
   detection-order preference for `ucrt64` in doc 03 — flagged here for the same
   reason.
8. **Real race condition: a second Run can misdeliver its command as program input**
   (doc 03, found by adversarial review). If a student clicks Run again while an
   earlier run is still waiting at a `scanf`/`cin` prompt, the reused terminal's
   `sendText()` call is typed into the *waiting program*, not executed as a new
   command. This is a genuine correctness bug in the original architecture, not a
   theoretical edge case — doc 03 now requires one-active-run-per-file as a hard
   invariant before this ships.
9. **Marketplace publishing plan is time-sensitive.** Verified against current
   official VS Code publishing docs: global Azure DevOps Personal Access Tokens for
   Marketplace publishing are being retired **December 1, 2026**, in favor of
   Microsoft Entra ID-based publishing. Doc 07's publishing pipeline must be built
   against the Entra ID path from the start, not the soon-to-be-retired PAT flow.
10. **Compiler bootstrap is a real, underspecified engineering task**, not a minor
    detail (doc 06's new checklist) — hash verification, safe extraction, DLL
    discoverability, and antivirus handling all need real design work in Phase 3.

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
