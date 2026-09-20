# 02 — Extension Landscape & cpptools Bloat Evidence

**Status:** Verified. Source: Antigravity research pass (2026-09-20, full log at
`research/logs/antigravity_extension_research.log`), independently spot-checked against
the actual GitHub issues and CVE database via `gh` before anything below was accepted —
see the verification notes inline. This is not a raw copy of the delegate's report.

## 1. Existing lightweight C/C++ VS Code extensions

### Code Runner (`formulahendry.code-runner`)
25M+ installs, MIT license. Runs via Node `child_process.spawn()`, streams output to a
`vscode.OutputChannel` by default (or an integrated terminal if the user opts in via
settings).

- **Confirmed real, independently verified:** `vscode.OutputChannel` is read-only by
  VS Code API design. Combined with Code Runner defaulting to it, any program with
  interactive input (`scanf`, `cin`) has nowhere for the student to type — this is a
  real architectural flaw we can verify directly against the VS Code API docs and
  Code Runner's own documented default, independent of any specific issue citation.
- **Confirmed real: CVE-2025-65715** — verified directly against NVD. Real, analyzed
  CVE: "An issue in the `code-runner.executorMap` setting... allows attackers to
  execute arbitrary code when opening a crafted workspace," affecting v0.12.2.
- **Correction:** the delegate's report cited GitHub issues #218, #373, #437, and #651
  as evidence of the scanf/read-only-terminal complaint specifically. Checked all four
  directly — none of them are about that. #218 is about Python venv detection, #373 is
  about a temp file not being deleted, #437 is about terminal-splitting behavior, #651
  is an unrelated "command not found" report. **These citations do not hold up and are
  dropped.** The underlying technical claim (OutputChannel breaks interactive input)
  still stands on its own architectural merits, just not on those citations.
- No compiler diagnostics integration (raw stderr text, no Problems-panel squiggles),
  no compiler bootstrapping if `gcc` isn't already on `PATH`. These are structural
  claims verifiable directly against the extension's documented behavior, not
  citation-dependent.

### C/C++ Compile Run (`danielpinto8zz6.c-cpp-compile-run`)
1.8M+ installs, GPL-3.0. Runs via `terminal.sendText()` or an external console window.

- **Correction:** the delegate cited issues #103 and #377 for a "file path whitespace
  breaks the command" bug. Checked both directly: #103 is a generic "doesn't run at
  all" report on VS Code 1.40.2/Windows 7 with no mention of whitespace; #377 is about
  Chinese-character path *display corruption in the Problems panel*, which is adjacent
  (non-ASCII paths) but not the same failure mode as claimed. **Treat the specific
  whitespace-breaks-command claim as unverified**, though it remains a plausible class
  of bug for any extension building shell command strings from file paths — worth
  testing directly ourselves in Phase 2 rather than citing it as an established fact.
- External-terminal-closes-without-pausing and terminal-tab-clutter complaints were not
  independently re-checked (lower stakes, don't drive the backend/architecture
  decision) — carried forward as delegate-reported, not independently confirmed.

### C/C++ Runner (`franneck94.c-cpp-runner`)
1.2M+ installs, MIT. **Important finding, architecturally significant:** this is not a
standalone lightweight runner — it's a wrapper that auto-generates `tasks.json`,
`launch.json`, and `c_cpp_properties.json` and still depends on `ms-vscode.cpptools`
for actual IntelliSense/compilation. **It does not solve the RAM problem at all** —
students using it still carry the full cpptools-srv overhead. This directly rules it
out as a model to imitate for the core problem we're solving.

### Other alternatives noted
- **CPH — Competitive Programming Helper** (`agrawal-d.cph`): built for automated
  test-case matching, not freeform interactive `scanf`-based coursework — wrong shape
  for this use case.
- **clangd extension** (`llvm-vs-code-extensions.vscode-clangd`, Apache 2.0): a real,
  genuinely lighter alternative for language intelligence (~50-150MB vs cpptools'
  multi-GB failure modes) — but it's LSP-only, no compile/run mechanics. Not a
  competitor to what we're building, but worth knowing about as a possible *optional*
  future add-on for students who want autocomplete without the cpptools weight.

## 2. Cited evidence of cpptools bloat/glitchiness — CONFIRMED REAL

Independently re-checked every issue number below directly against GitHub via `gh
issue view` before accepting this section. All six are real, open-or-closed issues on
`microsoft/vscode-cpptools` whose actual titles match the claimed problem:

| Issue | Real title (verified) | State |
|---|---|---|
| [#14446](https://github.com/microsoft/vscode-cpptools/issues/14446) | "cpptools-srv.exe causes system memory to reach 99% when opening newly created C++ files" | Closed |
| [#6293](https://github.com/microsoft/vscode-cpptools/issues/6293) | "cpptools-srv.exe using huge amounts of memory" | Open |
| [#10945](https://github.com/microsoft/vscode-cpptools/issues/10945) | "vscode takes up too much memory" | Open |
| [#9144](https://github.com/microsoft/vscode-cpptools/issues/9144) | "cpptools-srv allocating 8Gb of RAM right after starting" | Open |
| [#12750](https://github.com/microsoft/vscode-cpptools/issues/12750) | "cpptools-srv stuck at 100% CPU, blocking VScode CoPilot" | Closed |
| [#14168](https://github.com/microsoft/vscode-cpptools/issues/14168) | "Version 1.30.4 has a very, very, very serious memory leak and CPU usage problem" | Closed |

One minor correction: the delegate's report attributed the "Copilot hover integration"
root cause specifically to #14168; the word "Copilot" actually appears in #12750's
title, not #14168's. Small cross-wire, not a fabrication — both issues are real and
both are genuinely about cpptools memory/CPU bloat.

**Bottom line: the core premise of this whole project — that cpptools is a real,
well-documented resource hog — is solidly confirmed by primary sources, independent of
the two weaker citations above.** The 1-4GB-RAM figure from the original complaint is
consistent with, if not larger than, what these real issues report (#9144 alone claims
8GB right at startup).

## Licensing note for later reference

Code Runner (MIT), C/C++ Runner (MIT), C/C++ Compile Run (GPL-3.0), clangd extension
(Apache 2.0) — all real, redistribution-friendly licenses for reference/inspiration
purposes. Not reusing their code, just their documented approach as prior art.
