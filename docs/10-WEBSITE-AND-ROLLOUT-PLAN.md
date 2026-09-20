# 10 — Website & Classmate Rollout Plan

**Status:** First-pass draft, now that docs 06/07 have settled the install-flow
options. One item stays genuinely open (marked below) pending a hands-on test that
hasn't happened yet — this doc will need a final pass once that test runs in Phase 5.

## Scope

The eventual public-facing webpage: what it needs to communicate, in what order, and
how classmate feedback gets back to the owner.

## 1. Page content (first pass)

1. **What it is, in one line** — "a lighter way to compile and run C/C++ in VS Code,
   without the lag."
2. **Install action** — primary: a one-click Marketplace install button/link
   (`vscode:extension/<publisher>.<name>`, per doc 07 — **pending the hands-on
   verification that link actually behaves as expected**; falls back to "search
   `<extension name>` in the VS Code Extensions view" as plain text instructions if the
   deep link isn't reliable). Secondary, clearly labeled "for offline lab machines
   only": a raw `.vsix` download with the honest 6-7 step manual install instructions
   from doc 07 — not hidden, since students on that path need to know it won't
   auto-update.
3. **What to expect** — a short "first run" walkthrough matching the real 4-step
   journey from doc 06, including what happens if no compiler is detected.
4. **Known limitations, stated plainly** — not "100% working, no problems ever" (see
   doc 05/09 on why that framing was dropped); instead, a short honest list of what's
   tested and what isn't yet.

## 2. Rollout sequence

Only after Phase 4's 1-week solo dogfooding is genuinely clean (per the owner's own
stated plan — this is not negotiable ahead of schedule):

1. Package and publish (doc 07).
2. Stand up the webpage.
3. Share with a small number of classmates first (not the whole class at once) to
   catch anything Phase 4's solo testing couldn't — a first-year student's machine and
   habits won't be identical to the owner's.
4. Wider class rollout only after that small group reports no new blocking issues.

## 3. Feedback loop

A single, low-friction channel (a shared form, or a class group chat thread) rather
than asking classmates to file GitHub issues — matches the actual audience (non-
technical first-year students), not a developer-tool assumption. The owner triages
and, where a real bug is found, follows the same regression-checklist discipline from
doc 05 rather than one-off patching.
