# Roadmap

Development is organised into **small, self-contained chunks**. Each chunk
ends with tests passing, a clean commit, and its status recorded. This lets
the work pause and resume cleanly across sessions.

## Phase 0 — safe extraction (working end-to-end converter)

| # | Chunk                                                                | Status      |
|---|----------------------------------------------------------------------|-------------|
| 1 | Skeleton + foundations (errors, models, protocols, handoff docs)     | ✅ done     |
| 2 | `discover_inputs` (spec §6) + unit tests                             | ✅ done     |
| 3 | `XRMMapH5Reader` (spec §7) + synthetic HDF5 fixture + tests          | ✅ done     |
| 4 | `HyperSpyBuilder` (spec §8) + axis-order tests                       | ✅ done     |
| 5 | `HSpyWriter` (spec §9.4) + `convert_file` (spec §11.2) + e2e test    | ✅ done     |

**Phase 0 complete.** The converter has a working end-to-end Python API.
`from axiomm.io.converters import convert_file` reads an XRM-style HDF5
file and produces an `.hspy` with correctly-labelled axes and the AXIOMM
metadata namespace intact.

## Phase 1 — usability

| # | Chunk                                                                | Status      |
|---|----------------------------------------------------------------------|-------------|
| 6 | CLI `axiomm-convert` (spec §10.4) + `convert_many` + CLI tests       | ⛔ blocked* |
| 7 | Manifest writer (spec §9.5) + logging (§14) + provenance (§15)       | ✅ done     |
| 8 | Optional Tk dialogs (spec §10.5) + notebook helpers (§10.6)          | ⛔ blocked* |

\* Chunks 6 and 8 are blocked on a deferred decision about whether the UX
layer lives entirely under `axiomm.io.converters.ux.*` (as spec §10
says) or splits its generic pieces up to a package-wide `axiomm.ux.*`
so future AXIOMM tools can reuse them. The decision is paused until
a second AXIOMM tool's UX needs are visible.

Chunks 6 and 8 are the only outstanding Phase 1 work and remain
blocked. Chunk 7 shipped in isolation because it is independent of
UX. With Phase 2 now also done (see below), the next unblocked
direction is Phase 3 (extensibility) or finally picking the UX
layout to unblock Chunks 6 and 8.

## Phase 2 — configurability and validation

Spec §23.

| # | Chunk                                                                | Status      |
|---|----------------------------------------------------------------------|-------------|
| 9 | Stricter axis validation + `roi_variant_index` for real XRM files    | ✅ done     |
| 10 | Restructure `payload.metadata["AXIOMM"]` to spec §15 nested layout  | ✅ done     |
| 11 | Real-file regression fixture + scientific-constant justification    | ✅ done     |

**Phase 2 complete.** The converter ships with strict axis
validation, configurable ROI variant selection, a nested AXIOMM
metadata namespace (spec §15) mirrored by a v2 manifest schema, and
an end-to-end regression against a realistic-shape XRM fixture. The
Phase-2-residual question of the three scientific constants
(``energy_scale``, ``roi_limit_scale``,
``fallback_field_width_um``) was reframed in Phase 4 as an
architectural problem — see the *Phase 4* section below.

The configurable reader, parameterised scientific constants,
and the provenance classification listed in spec §23 already shipped
in earlier chunks (3 and 7); Phase 2 picks up the remaining items.

## Phase 3 — extensibility

Spec §23.

| #  | Chunk                                                              | Status     |
|----|--------------------------------------------------------------------|------------|
| 12 | Reader/writer registry (no plugin discovery yet)                   | ✅ done    |
| 13 | Plugin discovery via Python entry points                           | ✅ done    |
| 14 | Generic HDF5 schema-driven reader prototype                        | ✅ done    |

"Additional output writers" moved to the *Backlog* (no chunk number
assigned) — parked until a specific scientific need surfaces.

**Chunk 12 — done.** `axiomm.io.converters.registry` exposes a
small `Registry` class plus `register_reader` / `register_writer` /
`get_reader` / `get_writer` / `iter_readers` / `iter_writers`
module-level helpers. The reader/writer entries are kept as lazy
string specs (`"module.path:ClassName"`), so registering the built-in
`XRMMapH5Reader` still does not pull in `h5py` until the name is
actually resolved. `workflows.convert_file` now goes through the
registry instead of a hand-rolled dict.

**Chunk 13 — done.** Third-party packages can now register their
own readers and writers via Python entry points (groups
`axiomm.readers` and `axiomm.writers`). `load_plugins()` runs at
registry-load time, discovering plugins via
`importlib.metadata.entry_points`. Broken plugins are tolerated
during auto-dispatch (`reader="auto"`) — `Registry.__iter__` logs
and skips factories that fail to instantiate — but direct
`get_reader("name")` still raises so explicit calls remain strict.
See the wiki [Converter](Converter#extending-axiomm-with-custom-readers-and-writers)
page or `docs/user/converter.md` for the plugin-authoring guide.

**Chunk 14 — done.** `GenericHDF5MapReader` reads any XRM-shaped
HDF5 file at arbitrary HDF5 paths, driven by an `HDF5MapSchema`
(structure: where each piece lives in the file) and an
`HDF5MapCalibration` (scientific values: per-channel energy width,
ROI unit interpretation, navigation geometry — renamed from
`HDF5MapConfig` at Chunk 18). The XRM-Map / Larch convention is
exposed as a `XRMMAP_H5_SCHEMA` constant so users can re-use or
modify it (e.g. via `dataclasses.replace`). Shared primitives
(`read_environ_table`, `read_roi_table`,
`resolve_navigation_scale`) live in `hdf5_helpers` so both readers
go through one implementation.

## Phase 4 — calibration provenance & resolution

Driven by the geology team's policy reply (2026-06-12) and
Francesco's same-day metadata audit on the inherited
`Maps-HDF5` dataset. No specific values were confirmed; the team
returned an *architecture* instead — readers must walk a named
resolution ladder rather than apply legacy constants silently.

| #  | Chunk                                                                                                              | Status     |
|----|--------------------------------------------------------------------------------------------------------------------|------------|
| 15 | Calibration provenance primitives (`CalibrationSource`, `ConversionMode`, `ResolvedValue`), payload + manifest plumbing | ✅ done    |
| 16 | Resolution-ladder helpers + mode plumbing in both readers; new diagnostic codes                                     | ✅ done    |
| 17 | Legacy preset extraction (`XRMMAP_LEGACY_APS_13_ID_E_PRESET_V1`), `XRMMapH5Config` split into schema + calibration  | ✅ done    |
| 18 | Explicit `roi_limit_units` + explicit-geometry spatial; `HDF5MapConfig` rename; default mode flipped to `generic`   | ✅ done    |
| 19 | Documentation closure: user-guide calibration-resolution section, wiki sweep, status/docs updates         | ✅ done    |

**Phase 4 complete.** Every scientific calibration value flows
through the **`source_metadata` → `user_config` → `legacy_preset`
→ `inferred` → `unknown`** ladder, gated by the active
`ConversionMode` (`legacy`, `generic` *(default)*, `strict`,
`diagnostic`). The integer→keV multiplier for ROI limits is
derived from the resolved `roi_limit_units` token + `energy_scale`,
removing the centi-keV ↔ channel-index degeneracy that the audit
flagged for the inherited dataset. Strict mode raises
`CalibrationUnresolvedError` when a required value can't be
resolved. The historic constants `40.96 / 4096`, `0.01`, `500.0`
now live in the named preset
`XRMMAP_LEGACY_APS_13_ID_E_PRESET_V1` and are honoured only when
the active mode permits preset fallback. See **[[Converter]]** →
*Calibration resolution* for the precedence table, the math, and
worked examples.

## Stage two — analysis-tool suite (in progress)

With the converter (stage one) complete, work has begun on the
**analysis-tool suite**: the tools that turn a converted signal into
decomposition, clustering, mineral labelling, and reports. These are
extracted from the author's exploratory MELTS scripts and re-homed under
`axiomm.analysis.*`, each independently runnable and now tied together by a
one-call front door, `axiomm.Pipeline`. Design:
[`docs/specs/stage_two_analysis_tools_design.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/specs/stage_two_analysis_tools_design.md).

> 🧭 **Start here: `axiomm.Pipeline`.** The analysis chain is now
> runnable in one call — `from axiomm import Pipeline; Pipeline().run("map.bcf")`
> — returning a single readable, saveable result; the individual tools
> stay available for tuning a stage. A friendly UX layer is still to
> come; see the pipeline quick start in the
> [README](https://github.com/FrancescoPerrone/axiomm#quick-start--the-pipeline)
> and [`docs/user/analysis.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/analysis.md).

| #  | Chunk                                                                 | Status  |
|----|-----------------------------------------------------------------------|---------|
| S0 | Shared foundations: `axiomm.analysis` errors, base payloads, backend registry, reference-library scaffolding | ✅ done |
| S1 | `decomposition` — PCA backend (scikit-learn, on the neutral payload)  | ✅ done |
| S2 | `clustering` — GMM backend (first composable pair)                    | ✅ done |
| S3a | `mineralogy.reference` — provenance-tagged mineral library (O-excluded) | ✅ done |
| S3b | `analysis.peaks` — peak identification / net intensity (standalone)   | ✅ done |
| S3c-1 | `quant.kfactors` — theoretical Cliff-Lorimer k-factors (xraylib) | ✅ done |
| S3c-2 | `quant.cliff_lorimer` — net intensities + k-factors → wt%        | ✅ done |
| S3c-3 | `quant.reliability` — reliability gate (cluster means not auto-quantitative) | ✅ done |
| S3d | `mineralogy.match` — exploratory mineral matching (candidate rankings) | ✅ done |
| S5 | `axiomm.pipeline` — one-call front door composing the analysis chain  | ✅ done |
| S4 | `reporting` — interactive per-run report (spectra, maps, tables, raw-map navigator) | ✅ done · hub → UX |
| S6 | Second backends: UMAP, HDBSCAN                                         | ✅ done |
| S7 | **Phase-map science: honest recalibration + classification** — line-overlap detection; observation-coverage gate; per-pixel I0/dead-time normalization; a pluggable **classification policy** (species / family / unresolved); quant stays exploratory | ✅ in progress |
| S8 | **Multi-energy fusion** (N-energy quantification) — optional, general, pluggable | 🔭 planned |

> 🔬 **Stage-two scientific recalibration (S7).** A real-data run surfaced a Ba Lα /
> Ti Kα emission-line overlap that corrupted compositions; AXIOMM now detects
> unresolvable line overlaps and the matcher **abstains when a candidate cannot
> explain the observed composition.** Spectra are put on a *per incident photon*
> footing by per-pixel I0 + dead-time normalization when the scalers are present.
> And **how a cluster becomes a label is now a policy you choose**, kept separate
> from the matching evidence: name a specific species when the match is clear, the
> mineral **family** when species discrimination isn't supported, or **unresolved**
> when the evidence is too weak — swappable (`classification=`) without re-running
> the chemistry. Quantification remains an *uncorrected theoretical* estimate and
> matches are *candidate rankings, not validated identifications*. Records:
> `docs/dev/mineral_matching_bug_chain.md` and
> `docs/specs/stage_two_S7_classification_design.md`.

> 🔭 **Multi-energy fusion (S8, planned).** Some experiments image one region at
> several excitation energies to cover a wider element range (e.g. a low energy for
> light elements, higher for heavier). AXIOMM will optionally fuse such co-registered
> maps so each element is measured from its best energy — **N-energy, optional,
> pluggable**; single-energy stays the default. Design:
> `docs/specs/stage_two_multi_energy_fusion_design.md`.

**S0 done.** `axiomm.analysis` ships the shared substrate every tool
plugs into: an `AxiommAnalysisError` hierarchy, `Diagnostic` /
`AnalysisProvenance` / `AnalysisResult` payload bases, a
protocol-agnostic backend `Registry` with entry-point discovery, and
`ReferenceLibrary` scaffolding. Pure standard library, zero import side
effects.

**S1 done.** `axiomm.analysis.decomposition` provides the `Decomposer`
protocol and a default scikit-learn **PCA** backend that runs on the
neutral payload — no mandatory HyperSpy dependency. The number of
components is the user's choice (`n_components=None` keeps them all);
nothing is baked in. Ships a registry, a `decompose()` convenience, and
file adapters for standalone use. An optional HyperSpy-parity backend
(S1b) is a follow-up.

**S2 done.** `axiomm.analysis.clustering` provides the `Clusterer`
protocol and a default **Gaussian-mixture** backend that clusters the
decomposition loadings. Following the domain/pipeline split, the
clusterer is pure (features → labels) and never touches the source
signal; per-cluster **mean spectra** are a separate aggregation
(`compute_cluster_means`). The number of clusters is the user's choice —
required, never a baked `k`. Labels are treated as identifiers (an
explicit `cluster_ids` ordering, HDBSCAN-noise safe). HDBSCAN is a
future backend (S6).

**S3 is grounded in corrected science.** Mineralogy was re-based on the
project's corrected pipeline: **oxygen is excluded** from structural
matching (it is below the usable EDS window and, shared across an all-oxide
library, drowns the discriminating cations); quantification will be
**Cliff-Lorimer** (background-subtracted net peak intensities + theoretical
k-factors), not raw-count ratios; and oxidation-only pairs (e.g.
Magnetite/Hematite) surface as **ambiguous** rather than a false confident
pick. S3 is split into four tools — reference, peak identification,
quantification, matching — each usable standalone and in the pipeline.

**S3a done.** `axiomm.analysis.mineralogy.reference` provides the
provenance-tagged mineral library (44 endmembers incl. a silicate-glass
endmember) and per-element X-ray/chemical data; the reference owns O/Br/I
exclusion and normalized cation-vector construction. Registered as
`minerals_default_v1`; users can supply their own.

**S3d done — exploratory mineral matching.** `axiomm.analysis.mineralogy.match`
ranks a quantified cluster against a mineral reference and returns **candidate
matches with scores and evidence — never a validated identification.** It
converts the cluster's cation mass fractions and every reference endmember to
one common molar/element basis before scoring (so mass fractions are never
compared to stoichiometric cation counts), keeps the measured structural
elements F/S/Cl while excluding O, treats below-floor and unmeasured elements as
*censored*, not zero, and refuses to present a sparse overlap as a confident
match (a support-aware eligibility gate). Reliability is required by default;
`exploratory_only` clusters are ranked only on an explicit opt-in that keeps its
warning. The reference library is basis-audited (`minerals_default_v2`, with a
reproducible derivation manifest). Where the observed chemistry falls outside
the reference, the honest result is **abstention**, not a forced label.

**S5 done — the one-call front door.** `axiomm.Pipeline` composes the analysis
chain — decomposition → clustering → cluster spectra → peaks → quantification →
reliability → mineral matching — into a single object that reads like plain
English: `from axiomm import Pipeline; result = Pipeline(beam_energy_kev=20).run("map.bcf")`.
It hands back one `PipelineResult` with plainly-named views (`result.clusters`,
`result.phase_map`, `result.summary()`) and a `save()`/`load` round-trip built
on the existing strict, versioned adapters. It does as much as the data and
settings allow and **skips honestly** — with no beam energy or reference it
stops after clustering (recording a diagnostic), and a cluster whose chemistry
falls outside the reference library is reported `"unresolved"` rather than
mislabelled. It reads a file path (auto-detecting the reader) or an in-memory
payload, and is deterministic under a fixed seed. Importing AXIOMM stays free of
side effects — the front door loads lazily. This is the recommended entry point;
a friendly UX layer builds on top of it next.

**Each stage is selectable.** The dimensional-reduction and clustering stages
are pluggable: `reduction=` and `clustering=` each accept a backend **name**, a
constructed **instance**, or a `{"name": ..., **options}` **dict**, while `None`
keeps the seeded PCA/GMM defaults — so the one-line call stays effortless and a
pipeline can mirror the exact choices an analysis calls for. New backends
register under a name and become selectable through the same fields with no
pipeline change, which is the socket the **S6** backends (UMAP, HDBSCAN)
plug into.

**S4 done — reporting.** A finished run renders into a **single self-contained
HTML report** — mean spectra with identified peak lines, the phase map, cluster
tables, and (when the reduction kept ≥2 components) a reduction-embedding scatter
coloured by cluster. Sections are conditional, so a run reports only the stages it
ran. `result.report_html("report.html")` writes it (never silently overwriting);
`result.workflow_html("workflow.html")` writes an auto-generated workflow figure of
the tools used and how they connect, reconstructed from the run's provenance. The
report model is headless (`render_report`); a friendlier UX layer for it comes next.

**S6 done — second backends.** Two alternatives now register alongside the
defaults and are selectable through the same `reduction=` / `clustering=` fields:
a density-based **HDBSCAN** clusterer (via scikit-learn's bundled `HDBSCAN`, no
extra dependency — it discovers the number of clusters and carries unassigned
pixels as noise) and a **UMAP** decomposer (the optional `umap-learn` extra, loaded
lazily with a clear error when absent). Choosing HDBSCAN needs no cluster count;
the pipeline only supplies `n_clusters` to fixed-count backends like GMM. This is
the payoff of the pluggable-stage design: the algorithms plugged into the existing
sockets with no change to the one-line call.

The stage-two pipeline now also runs, deterministically by default, on **real
measured data**: a small pluggable `bruker_bcf` reader ingests a real EDS
spectrum image into the neutral payload, and the full sequence (decomposition →
clustering → cluster spectra → peaks) runs end to end. On out-of-reference
chemistry it abstains, as designed. This is pipeline-execution evidence, not
standards-based quantitative validation — which remains mandatory before any
quantitative-accuracy or validated mineral-identification claim.

**S3c-3 done — S3c complete.** The quantification **reliability gate**
closes the glass/K review: a cluster mean is never automatically a
validated composition. Clustering now also reports each cluster's
within-cluster spectral heterogeneity and total counts; the gate flags
elements below a reliable count as *below the quantification limit* and
marks mixed or undercounted clusters *exploratory-only*, with reasons.
It flags and diagnoses; it does not assert a single physical cause, and
the raw numbers are left untouched. All thresholds are the user's to set.

**S3c-2 done.** `axiomm.analysis.quant.quantify` turns per-line net
intensities into **element and oxide weight percents** using the
Cliff-Lorimer ratio with the theoretical k-factors — the step that makes
the numbers quantitative rather than raw counts. Iron is reported as FeO
(EDS cannot resolve its oxidation state), halogens as elements. It reports
the numbers only; deciding which of those numbers are trustworthy is the
next step (S3c-3).

**S3c-1 done.** Quantification lives in a general `axiomm.analysis.quant`
subpackage (EDS wt% quantification is not mineral-specific). The first
piece computes **theoretical Cliff-Lorimer k-factors** from first
principles (xraylib fundamental parameters) — the element-sensitivity
corrections that turn raw peak intensities into real concentrations. The
excitation energy is the user's to set (no baked beamline value), and
every k-factor carries its provenance.

**S3b done.** `axiomm.analysis.peaks` provides peak identification — the
background-corrected net intensity of each element line — as a standalone
tool and a pipeline step. It is built **pluggable**: the flanking-window
net-intensity method is the first backend, with room for alternative
methods (different smoothing techniques, Beer-Lambert absorption, and
interactive variants) behind the same interface.

**Quantification will not over-claim (S3c).** A GMM cluster mean is a
statistical average over pixels that may mix phases or sit on boundaries,
so it is not automatically a valid quantitative phase spectrum. S3c's
quantification therefore includes a **reliability gate**: it distinguishes
cluster summaries accepted for quantitative reporting from exploratory-only
ones, reports an element below reliable quantification as *below the
quantification limit* rather than a false-precise number, and keeps the
raw cluster means available for exploration. The software flags and
diagnoses; it does not assert a single physical cause.

**Standing rule — parameter autonomy.** Values hard-coded in the
original MELTS scripts (PCA `output_dimension=15`, GMM `k=7`, …) were
chosen for one situated dataset. AXIOMM does **not** bake them in as
defaults; the user chooses. A follow-up tool to *suggest* a principled
component count (scree/elbow, explained-variance thresholds) is on the
backlog.
