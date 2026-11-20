# Tools in AXIOMM

AXIOMM is organised as a collection of focused tools. This page lists each
tool, its current state, and where to read more.

> 🛠 **Status legend.** *Planned* — agreed but not started.
> *In progress* — actively being implemented.
> *Available* — usable in current `main`.

## Current tools

| Tool       | Module                       | Status                  | Entry point                  | Documentation     |
|------------|------------------------------|-------------------------|------------------------------|-------------------|
| Converter  | `axiomm.io.converters`       | Phase 0 complete (pre-alpha) | `convert_file(input_path, …)` | **[[Converter]]** |
| Analysis suite | `axiomm.analysis.*`      | In progress (tools usable standalone) | `decompose`, `cluster`, `NetIntensityMeasurer`, `compute_k_factors`, `quantify`, `match_minerals`, `classify_clusters` | **[[Analysis]]** |
| Pipeline   | `axiomm.Pipeline`            | Available (one-call front door, pluggable stages) | `Pipeline(...).run("map.bcf")` | **[[Analysis]]** |
| Reporting  | `axiomm.analysis.reporting`  | Available (HTML report + workflow figure) | `result.report_html(...)`, `result.workflow_html(...)` | **[[Analysis]]** |

## Conventions

- New tools live under a clear top-level subpackage
  (`axiomm.io.converters`, future `axiomm.<area>.<tool>`).
- Each tool exposes a public Python API and, where appropriate, a CLI and
  notebook adapters. The core implementation must remain headless (no GUI,
  no prompts at import time).
- Each tool gets its own wiki page and, when stable enough, its own user
  guide under `docs/user/` in the repository.

This list is the index of what AXIOMM currently *does*. Anything not
listed here does not yet exist.
