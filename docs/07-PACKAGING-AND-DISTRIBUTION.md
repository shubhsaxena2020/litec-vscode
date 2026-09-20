# 07 — Packaging & Distribution

**Status:** Revised after a Codex adversarial review (2026-09-20, full log at
`research/logs/codex_review_of_antigravity_docs.log`) that fact-checked the original
draft's "3 steps, zero warnings" framing directly against current official VS Code
docs and source, and caught a real, time-sensitive publishing-workflow change. The
tension with the original brief is still open, now with more accurate inputs.

## 1. Packaging tool

`@vscode/vsce` to build the `.vsix` package — unchanged, still correct.

## 2. Distribution channel comparison — corrected

| Channel | Setup cost (one-time, for us) | Student-side reality | Update mechanism |
|---|---|---|---|
| **VS Code Marketplace** | Microsoft account, publisher registration; **verified via current official docs: global Azure DevOps Personal Access Tokens for publishing are being retired December 1, 2026** — Microsoft's own current documentation recommends Microsoft Entra ID-based publishing instead. **Don't build the publishing pipeline around PATs; use the Entra ID path from the start.** | 3 user actions (open Extensions view, search, click Install) — but **not warning-free as originally claimed**: since VS Code 1.97, installing a third-party-publisher extension can trigger a publisher-trust prompt, verified against current VS Code security docs. | Automatic **only when enabled and permitted** — verified: updates are delayed by a default 2-hour window, only apply to enabled extensions, may require an extension-host restart, and can be blocked entirely by administrator policy. Not the unconditional "pushes silently" originally claimed. |
| **Open VSX** | Eclipse Foundation account, publisher agreement | Not usable for students on stock VS Code (hardcoded to Microsoft's Marketplace) | Automatic, VSCodium only |
| **Raw `.vsix` on a webpage / GitHub Release** | `vsce package` + host the file | 6-7 steps, browser security warning | **Confirmed: VSIX installation disables automatic updates by default** — the webpage must show installed version, release date, and manual update instructions; ideally a checksum too, since there's no Marketplace-level integrity guarantee on this path. |

## 3. The tension with the original brief — updated with verified findings

The owner's original request described hosting "the download and extension setup" on
a webpage; raw `.vsix` distribution matches that literally but costs 6-7 friction-heavy
steps. Marketplace is fewer steps but not literally "download from our page," and (per
the correction above) isn't actually warning-free or silently self-updating either —
softer claims than the first draft made.

**The `vscode:extension/<publisher>.<name>` deep link — now independently verified,
with real limits, not just documented-but-untested:**

- **Confirmed real and current**: Microsoft's own official Java extension
  documentation uses exactly this link format today, and current VS Code source still
  contains the extension-URL-handling code path.
- **Confirmed it cannot install VS Code itself** — it's an OS-level protocol handoff.
  If VS Code isn't installed, or its protocol handler isn't registered with the OS,
  the link does nothing.
- **Confirmed asymmetric across platforms**: Windows registers it via
  `app.setAsDefaultProtocolClient()`, Linux via a `.desktop` entry — and VS Code's own
  issue tracker documents that ZIP/portable builds on either platform may not register
  the handler at all. Not independently tested on Linux by either delegate in this
  session.
- **Not always literally "one click"**: a student can still hit a browser
  "Open Visual Studio Code?" confirmation, a publisher-trust prompt, or a blocked
  Marketplace connection.

**Resolved design decision: use the deep link as a best-effort fast path with a
visible fallback, never as the sole install mechanism** — e.g. "click here to install;
if nothing happens, search `<publisher>.<name>` in the VS Code Extensions view." The
raw `.vsix` stays as the offline-lab-machine fallback, clearly labeled with its
no-auto-update limitation, not hidden.

## 4. Versioning & updates

Semantic versioning. Marketplace update behavior is real but conditional (see above,
not unconditional); the `.vsix` fallback path has no automatic update mechanism at
all — both facts need to be stated plainly on the eventual webpage (doc 10), not
smoothed into a single "it auto-updates" claim.
