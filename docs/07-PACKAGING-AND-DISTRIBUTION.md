# 07 — Packaging & Distribution

**Status:** First draft from Antigravity's research (2026-09-20), with one real tension
against the owner's original brief flagged explicitly below rather than silently
resolved — see the decision needed at the bottom.

## 1. Packaging tool

`@vscode/vsce` to build the `.vsix` package — current standard tooling, referenced
directly in Antigravity's research and consistent with general VS Code extension
documentation.

## 2. Distribution channel comparison (from research, step-counted)

| Channel | Setup cost (one-time, for us) | Student-side step count | Update mechanism |
|---|---|---|---|
| **VS Code Marketplace** | Microsoft account, Azure DevOps org, a Personal Access Token; ~5-15 min automated scan, no manual review, $0 cost | **3 steps**, zero OS security warnings: open Extensions view, search, click Install | Automatic — pushes silently to installed users |
| **Open VSX** | Eclipse Foundation account, publisher agreement | **Not usable** for students on stock VS Code — official VS Code is hardcoded to Microsoft's Marketplace, not Open VSX, without editing `product.json` | Automatic, but only for VSCodium users |
| **Raw `.vsix` on a webpage / GitHub Release** | `vsce package` + host the file, ~2 minutes | **6-7 steps**, including a browser security warning ("this file may harm your device") and manual "Install from VSIX" navigation | None — manual re-download for every update |

## 3. The tension with the original brief — flagged, not silently resolved

The owner's original request described hosting "the download and extension setup" on
a webpage. Taken literally, that points at raw `.vsix` distribution — but the research
above shows that path costs 6-7 friction-heavy steps per student, including a browser
security warning, directly working against the "under 4 steps" goal. Marketplace
publishing gets to 3 steps but isn't "a download from our webpage" in the literal
sense.

**A middle path worth testing (not yet verified hands-on):** a webpage can still host
the actual install action while using the Marketplace underneath, via VS Code's own
`vscode:extension/<publisher>.<name>` URI scheme — a link that, if VS Code and its URI
handler are already installed on the visiting machine, opens VS Code directly to the
extension's install page in one click. If this works as expected (needs a real,
hands-on test — not confirmed by either delegate, both did documentation-style
research), the webpage still feels like "click here to install," it still routes
through Marketplace's silent-update mechanism, and it likely lands close to the
"4 steps or fewer" target. **This needs a real test during Phase 5, not an assumption
carried into a public rollout.**

The raw `.vsix` path should still exist as an offline fallback (per doc 06) for
locked-down lab machines with no internet access to the Marketplace, exactly as
Antigravity's research recommended it — "backup only," not primary.

## 4. Versioning & updates

Semantic versioning (`major.minor.patch`), Marketplace's automatic push covers most
students; the `.vsix` fallback path has no automatic update mechanism, so any
lab-machine users on that path need a manual re-download notice — a real limitation to
communicate on the webpage itself, not hide.
