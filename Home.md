# AXIOMM Wiki

**AXIOMM** — *Automated X-ray Intelligence for Organising Mineral Mapping* —
is a Python package for spectroscopy.

This wiki is the public-facing documentation for AXIOMM. The package is in
**pre-alpha** and only a small portion of its eventual surface is
implemented. The wider scope of AXIOMM (analyses, automation, user-facing
APIs) is defined by the author and will be filled in as the package matures.

## Where to start

- **[[Tools]]** — the list of tools currently available inside AXIOMM:
  the converter, plus the stage-two **analysis** tools (usable standalone
  or through the one-call `axiomm.Pipeline` front door) — see [[Roadmap]].
- **[[Converter]]** — what AXIOMM's converter tool is for, what it can do
  today, what it cannot yet do.
- **[[Analysis]]** — the stage-two analysis tools (decomposition, clustering,
  peaks, mineralogy, quantification), with runnable examples.
- **[[Converter-Architecture]]** — how the converter is structured and why.
- **[[Known-Issues]]** — user-facing traps across AXIOMM (the legacy x/y
  swap, ROI shape mismatch on real files, the lazy/manifest no-ops, the
  overwrite policy). Read this before debugging surprising behaviour.
- **[[Roadmap]]** — the chunk-by-chunk development plan.
- **[[Development]]** — how AXIOMM is developed, including local setup and
  the rules contributors follow.
- **[[Specification]]** — pointer to the authoritative specification of
  the converter tool.
- **[[Glossary]]** — terms used across AXIOMM.

## Status at a glance

| Aspect              | State                                                       |
|---------------------|-------------------------------------------------------------|
| Package skeleton    | ✅ Chunk 1 — src layout, errors, models, protocols           |
| Input discovery     | ✅ Chunk 2 — `discover_inputs` (spec §6)                     |
| First XRM reader    | ✅ Chunk 3 — `XRMMapH5Reader` (config split into `HDF5MapSchema` + `XRMMapH5Calibration` at Phase 4, spec §7) |
| HyperSpy builder    | ✅ Chunk 4 — `HyperSpyBuilder` + `validate_axes` (spec §8)   |
| Writer + workflow   | ✅ Chunk 5 — `HSpyWriter` + `convert_file` (spec §9.4, §11.2) |
| **Converter MVP**   | ✅ **Phase 0 complete** — end-to-end Python API works         |
| Manifest + provenance | ✅ Chunk 7 — `<output>.axiomm.json` sidecar with metadata classification (spec §9.5, §15) |
| Logging cleanup     | ✅ Chunk 7 — `logging.getLogger(__name__)` per module (spec §14) |
| Stricter validation + ROI variants | ✅ Chunk 9 — name uniqueness, finite scales, `roi_variant_index` on the calibration dataclass (Phase 2.1) |
| AXIOMM metadata nested + manifest v2 | ✅ Chunk 10 — `{converter, axes, source, …}` per spec §15; manifest mirrors it (Phase 2.2) |
| Real-shape regression coverage | ✅ Chunk 11 — `realistic_xrmmap_h5` fixture + end-to-end regression suite (Phase 2 complete) |
| Documentation publishing | ✅ CI ready — `.github/workflows/docs.yml` (GitHub Pages) + `.readthedocs.yaml` (RTD); manual activation needed on either platform |
| Scientific-constant domain confirmation | ✅ resolved by Phase 4 — geology-team policy + 2026-06-12 metadata audit; calibration now flows through a named resolution ladder with explicit-unit / explicit-geometry fields and per-value provenance, default mode `generic`. See **[[Converter]]** → *Calibration resolution* |
| CLI + Tk + notebook | ⛔ Chunks 6 & 8 — blocked on UX-layout decision               |
| Reader / writer registry | ✅ Chunk 12 — `axiomm.io.converters.registry` with lazy-import factories (Phase 3.1) |
| Plugin discovery (entry points) | ✅ Chunk 13 — `load_plugins()` discovers `axiomm.readers` / `axiomm.writers` entry points; broken plugins logged + skipped (Phase 3.2) |
| Generic HDF5 schema-driven reader | ✅ Chunk 14 — `GenericHDF5MapReader` + `HDF5MapSchema` + `HDF5MapCalibration`; shared `hdf5_helpers` primitives (Phase 3.3) |
| Bruker `.bcf` reader | ✅ `BrukerBCFReader` (registered `bruker_bcf`, auto-detected) — reads SEM/STEM-EDS spectrum images via RosettaSciIO/HyperSpy at the edge |
| Calibration provenance + resolution ladder | ✅ Phase 4 (Chunks 15–19) — `CalibrationSource` / `ConversionMode` / `ResolvedValue`, named legacy preset, explicit `roi_limit_units` + `pixel_size_um` / `field_width_um`, default mode `generic`, per-value provenance on `signal.metadata.AXIOMM.calibration` |
| **Stage two — analysis suite** | 🚧 in progress — S0 + decomposition + clustering + mineralogy reference + peaks + k-factors + Cliff-Lorimer quantification + reliability gate + exploratory mineral matching (S3d) done, and now tied together by the one-call `axiomm.Pipeline` front door (S5), which also runs on real EDS data. A self-contained HTML report + auto-generated workflow figure (S4) and second backends — UMAP, HDBSCAN (S6) — are in; a UX layer is next — see [[Roadmap]] |
| Public API          | Not yet stable — do not depend on internals                  |
| Licence             | PolyForm Noncommercial 1.0.0                                 |

For the current state of the work, see the [[Roadmap]].

## A note on scope

This wiki deliberately avoids describing AXIOMM as anything other than "a
Python package for spectroscopy". The wider scope is intentionally open —
when the author specifies new tools or subsystems, their documentation
will be added to **[[Tools]]** and given a dedicated page. The stage-two
**analysis suite** is the first expansion beyond the converter; its
tools get dedicated pages once they are user-runnable (see [[Roadmap]]).
