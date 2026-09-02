# Converter — Architecture

The converter is decomposed into four pluggable core components plus a
separate UX layer. The four core components must be usable independently
of one another, headless, and free of GUI / prompt dependencies.

## The four core components

| # | Component         | Module                                   | Responsibility                                                  |
|---|-------------------|------------------------------------------|-----------------------------------------------------------------|
| 1 | Input discovery   | `axiomm.io.converters.discovery`         | Resolve file/directory + filters into a deterministic file list.|
| 2 | Readers           | `axiomm.io.converters.readers`           | Open a source file; return an `AxiommSignalPayload`.            |
| 3 | Signal builders   | `axiomm.io.converters.signals`           | Turn a payload into a backend-specific signal object.           |
| 4 | Writers           | `axiomm.io.converters.writers`           | Persist a signal to disk; optionally emit a manifest.           |

## The UX layer

`axiomm.io.converters.ux` (CLI, notebook helpers, optional Tk dialogs)
wraps the four core components. **The core components must never import
the UX layer**, so the package stays usable in scripts, servers, CI, and
headless containers.

## Data flow

```mermaid
flowchart LR
    A[Input path /<br>directory] --> B[discovery]
    B --> C[Reader<br>e.g. XRMMapH5Reader]
    C --> D[AxiommSignalPayload<br>neutral in-memory model]
    D --> E[SignalBuilder<br>e.g. HyperSpyBuilder]
    E --> F[Backend signal<br>e.g. HyperSpy Signal1D]
    F --> G[Writer<br>e.g. HSpyWriter]
    G --> H[Output file<br>+ optional manifest]
```

The neutral payload (`AxiommSignalPayload`) is the seam that keeps each
component swappable.

## Why this shape

- **Headless core, UX on top.** Lets the converter run in CI, scripts,
  or Jupyter without inheriting one another's dependencies (Tkinter,
  IPython widgets, etc.).
- **Format-agnostic readers.** HDF5 is the first source format, but
  vendor-specific binaries, NetCDF, or instrument streaming can drop in
  without disturbing the rest.
- **Backend-agnostic signal builders.** HyperSpy is the first backend,
  but alternative builders (xarray, RosettaSciIO dicts, plain NumPy) can
  be plugged in to serve different downstream pipelines.
- **Pluggable writers.** Output is not assumed to be `.hspy`. Manifests
  are emitted alongside outputs to make conversions reproducible.

## Where the building blocks live today

| Building block                                  | File                                                                 | Status      |
|-------------------------------------------------|----------------------------------------------------------------------|-------------|
| Neutral data model (`AxiommSignalPayload` etc.) | `src/axiomm/io/converters/models.py`                                 | ✅ Chunk 1  |
| Exception hierarchy                             | `src/axiomm/io/converters/errors.py`                                 | ✅ Chunk 1  |
| `Reader` / `SignalBuilder` / `Writer` protocols | `src/axiomm/io/converters/{readers,signals,writers}/base.py`         | ✅ Chunk 1  |
| `discover_inputs`                               | `src/axiomm/io/converters/discovery.py`                              | ✅ Chunk 2  |
| `XRMMapH5Reader` + helpers (schema/calibration split Chunk 17) | `src/axiomm/io/converters/readers/xrmmap_h5.py`                      | ✅ Chunk 3 + `roi_variant_index` Chunk 9 + Phase 4 split Chunks 17–18 |
| `HyperSpyBuilder` + `validate_axes`             | `src/axiomm/io/converters/signals/{hyperspy_builder,validation}.py`  | ✅ Chunk 4 + stricter checks Chunk 9 |
| `HSpyWriter`                                    | `src/axiomm/io/converters/writers/hspy.py`                           | ✅ Chunk 5  |
| `convert_file`                                  | `src/axiomm/io/converters/workflows.py`                              | ✅ Chunk 5  |
| `convert_many`                                  | `src/axiomm/io/converters/workflows.py`                              | ⏳ Chunk 6  |
| `ManifestWriter` + manifest schema              | `src/axiomm/io/converters/writers/manifest.py`                       | ✅ Chunk 7 + schema v2 Chunk 10 |
| Provenance classification (observed/inferred/assumed) | `src/axiomm/io/converters/readers/xrmmap_h5.py` (per-reader)    | ✅ Chunk 7  |
| Module loggers (`logger = logging.getLogger(__name__)`) | every converter module                                        | ✅ Chunk 7  |
| AXIOMM-namespace composers (`build_axiomm_namespace`, transformers) | `src/axiomm/io/converters/metadata.py`                | ✅ Chunk 10 |
| Realistic-shape regression fixture (`realistic_xrmmap_h5`) | `tests/io/converters/conftest.py` + `tests/io/converters/test_realistic_xrmmap_regression.py` | ✅ Chunk 11 |
| Reader / writer registry (`Registry`, helpers)  | `src/axiomm/io/converters/registry.py`                               | ✅ Chunk 12 |
| Plugin discovery (`find_reader_plugins`, `load_plugins`, entry-point groups) | `src/axiomm/io/converters/registry.py` | ✅ Chunk 13 |
| Shared HDF5 reading primitives (`read_environ_table`, `read_roi_table`, `resolve_navigation_scale`) | `src/axiomm/io/converters/readers/hdf5_helpers.py` | ✅ Chunk 14 |
| `HDF5MapSchema` + `XRMMAP_H5_SCHEMA` (structure-only)  | `src/axiomm/io/converters/readers/hdf5_schema.py`                    | ✅ Chunk 14 |
| `GenericHDF5MapReader` + `HDF5MapCalibration` (schema-driven reader) | `src/axiomm/io/converters/readers/hdf5_generic.py`           | ✅ Chunk 14 + `HDF5MapCalibration` rename Chunk 18 |
| Calibration primitives + ladder + named presets | `src/axiomm/io/converters/{calibration,presets}.py`                  | ✅ Phase 4 Chunks 15–18 |
| CLI (`axiomm-convert`)                          | `src/axiomm/io/converters/ux/cli.py`                                 | ⛔ Chunk 6 — blocked on UX-layout decision |
| Optional Tk dialogs / notebook helpers          | `src/axiomm/io/converters/ux/{tk_dialogs,notebook}.py`               | ⛔ Chunk 8 — blocked on UX-layout decision |

The complete chunk plan is in **[[Roadmap]]**.

## Known gotcha — HyperSpy axis-reversal vs numpy

HyperSpy orders `axes_manager.navigation_axes` (and `signal_axes`) in
**reverse** numpy order within each role group. For a numpy array of
shape `(d0, d1, d2)` constructed as `hs.signals.Signal1D(data)`:

| HyperSpy axis                  | numpy axis | numpy size |
|--------------------------------|------------|------------|
| `navigation_axes[0]`           | 1          | `d1`       |
| `navigation_axes[1]`           | 0          | `d0`       |
| `signal_axes[0]`               | 2          | `d2`       |

### How the legacy prototype tripped over this

`docs/specs/_legacy/converter_prototype.py` assigns axis names by tuple
position:

```python
xrf_data = hs.signals.Signal1D(data)   # data shape: (xdim, ydim, energy)
xrf_data.axes_manager.navigation_axes[0].name = 'x'  # actually numpy axis 1 → ydim
xrf_data.axes_manager.navigation_axes[1].name = 'y'  # actually numpy axis 0 → xdim
```

→ Prototype `.hspy` outputs have **silently swapped x and y axis
labels**. The data values are correct; only the axis names (and any
per-axis scale, if x and y differ) are wrong. Downstream tools that
trust the labels will operate on swapped coordinates.

### The rule for AXIOMM code

**Match `AxisSpec.index_in_array` to `hs_axis.index_in_array` when
assigning axes** — never iterate `navigation_axes` / `signal_axes` by
tuple position. The neutral `AxiommSignalPayload` carries
`AxisSpec.index_in_array` precisely so builders can do this mapping
correctly; see `axiomm.io.converters.signals.hyperspy_builder` for the
reference implementation. Any code of the form
`signal.axes_manager.navigation_axes[i].name = "..."` in AXIOMM is a
likely instance of this bug.

### Fix path for existing artefacts

Re-running `XRMMapH5Reader → HyperSpyBuilder` (or, from Chunk 5,
`convert_file(...)`) on the original `.h5` files produces correctly-
labelled `.hspy` outputs. The original `.h5` files are unaffected; only
the prototype-produced `.hspy` files need regeneration.
