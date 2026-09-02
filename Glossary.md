# Glossary

| Term                              | Meaning |
|-----------------------------------|---------|
| **AXIOMM**                        | *Automated X-ray Intelligence for Organising Mineral Mapping.* The Python package for spectroscopy whose development this wiki documents. |
| **Tool**                          | A user-facing utility inside AXIOMM (e.g. the converter). AXIOMM is a collection of focused tools. |
| **Converter**                     | AXIOMM's tool for turning instrument-specific data files into analysis-ready signal objects. Lives at `axiomm.io.converters`. |
| **Reader**                        | A converter component that opens a source file (e.g. HDF5) and returns an `AxiommSignalPayload`. See `axiomm.io.converters.readers`. |
| **Signal builder** / **builder**  | A converter component that turns an `AxiommSignalPayload` into a backend-specific signal object (HyperSpy, xarray, etc.). See `axiomm.io.converters.signals`. |
| **Writer**                        | A converter component that persists a signal object to disk and optionally emits a manifest. See `axiomm.io.converters.writers`. |
| **AxiommSignalPayload**           | The neutral, backend-agnostic in-memory representation of a signal. Carries the data, axis specs, metadata, provenance, and diagnostics. Defined in `axiomm.io.converters.models`. |
| **Axis spec** (`AxisSpec`)        | Description of one axis of an N-D signal: name, role (navigation vs. signal), size, units, scale, offset, index in the underlying array. |
| **Navigation axis**               | An axis indexing points in sample space (e.g. spatial *x*, *y*). |
| **Signal axis**                   | The dimension along which a signal is measured at each navigation point (e.g. energy channels). |
| **Lazy**                          | Read large data without materialising it into memory eagerly. `lazy=True` is the documented default on `convert_file` and on each reader's `read`; the *current* MVP reader downgrades it to an eager NumPy read and emits a `lazy_downgraded_to_eager` diagnostic. True lazy support is a future deliverable (spec §16). |
| **Diagnostic** (`Diagnostic`)     | A structured info / warning / error message attached to a payload so UX layers and manifests can surface it without lossy `print` calls. |
| **Provenance** / **`SourceProvenance`** | The dataclass that records where a payload came from: source file path, reader name and version, optional input hash. Its serialised form sits at `signal.metadata.AXIOMM.source` after a conversion (the key was renamed from `provenance` to `source` in Chunk 10 to match spec §15). |
| **`build_axiomm_namespace`**      | Single composer that builds the nested AXIOMM metadata namespace from a payload + workflow-level information. Lives in `axiomm.io.converters.metadata`. Used by both the HyperSpy builder (to populate `signal.metadata.AXIOMM`) and the manifest writer (to populate `manifest["axiomm_metadata"]`), so the two cannot drift apart. |
| **Phase 2 / Phase 3**             | The configurability+validation phase (Phase 2, Chunks 9–11) shipped strict axis validation, the `roi_variant_index` config field, the nested AXIOMM namespace, manifest schema v2, and the realistic-shape regression suite. Phase 3 (extensibility) is the next unblocked phase — reader/writer registry with plugin discovery and the generic HDF5 schema-driven reader. |
| **Manifest**                      | A JSON sidecar file (`<output>.axiomm.json`) emitted alongside an output file to record input/output paths, reader/writer used, axes summary, diagnostics, AXIOMM version, timestamp, the reader's configuration, and the provenance classification. Spec §9.5. Schema v2 (since Chunk 10) groups AXIOMM-specific content under an ``axiomm_metadata`` subkey that mirrors ``signal.metadata.AXIOMM`` exactly. |
| **`convert_file`**                | The single-call workflow orchestrator that drives reader → builder → writer and returns a `ConversionResult`. Lives at `axiomm.io.converters.convert_file`. Spec §11.2. |
| **`ConversionResult`**            | Frozen result returned by `convert_file`. Carries `input_path`, `output_path`, `manifest_path`, `reader_name`, `writer_name`, and the tuple of `Diagnostic`s collected during the conversion. Spec §9.6. |
| **Phase 0**                       | The first chunk-block of the converter implementation (Chunks 1–5). Phase 0 ends with a working end-to-end Python API for single-file conversion. Phase 1 adds CLI, manifest, logging, notebook helpers; Phases 2–3 add full configurability, validation, and plugin discovery. See **[[Roadmap]]** and spec §23. |
| **XRM map**                       | The first source format the converter targets: instrument-specific HDF5 files with `/xrmmap/...` datasets. |
| **HyperSpy `Signal1D`**           | The HyperSpy signal class used by the first concrete signal builder (one signal axis per navigation point). |
| **`.hspy`**                       | HyperSpy's native file format and the default output of the first writer. |
| **Headless core**                 | The rule that the four core converter components import no GUI / prompt code and have no side effects on import (spec §10.2, §24.1). UX lives in a separate wrapper layer. |
| **Chunk**                         | A small, self-contained, committable unit of development. See **[[Roadmap]]** and **[[Development]]**. |
