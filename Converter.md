# Converter

The **converter** is AXIOMM's tool for turning instrument-specific data
files into analysis-ready signal objects. It lives at
`axiomm.io.converters` and is the first tool being built inside AXIOMM.

The converter is *one of AXIOMM's utilities*, not the package's overall
purpose.

## What it does today

As of Chunk 5 — **Phase 0 of the spec is complete** — the converter has
a working end-to-end Python API:

- `discover_inputs(...)` (spec §6) — deterministic input discovery.
- `XRMMapH5Reader` + `HDF5MapSchema` + `XRMMapH5Calibration`
  (spec §7; split per Phase 4 Chunk 17) — first concrete reader for
  XRM-map style HDF5 files, returning a neutral
  `AxiommSignalPayload`.
- `BrukerBCFReader` — reads Bruker `.bcf` SEM/STEM-EDS spectrum images
  (registered as `bruker_bcf`, auto-detected by `reader="auto"`), using
  RosettaSciIO/HyperSpy at the edge. It maps axes by their true array
  index and preserves the source metadata and provenance, producing the
  same neutral `AxiommSignalPayload`, so `.bcf` files convert to `.hspy`
  through the standard pipeline. HyperSpy stays an optional dependency.
- `HyperSpyBuilder` + `validate_axes` (spec §8) — first concrete signal
  builder, turning a payload into a HyperSpy
  `Signal1D` / `Signal2D` / `BaseSignal` with correct axis labels and
  the AXIOMM metadata namespace under `signal.metadata.AXIOMM`.
- `HSpyWriter` (spec §9.4) — first concrete writer; saves the signal as
  `.hspy` and refuses to silently overwrite existing files.
- `convert_file(...)` (spec §11.2) — single-call orchestrator that
  drives reader → builder → writer and returns a frozen
  `ConversionResult`.

### One-call end-to-end example

```python
from axiomm.io.converters import convert_file

result = convert_file(
    input_path="A21_054_map.h5",
    output_path="A21_054_map.hspy",
    reader="xrmmap_h5",       # or "auto" — see below
    overwrite=False,          # default; refuses to clobber existing output
)

print(result.input_path)      # PosixPath('A21_054_map.h5')
print(result.output_path)     # PosixPath('A21_054_map.hspy')
print(result.reader_name)     # 'xrmmap_h5'
print(result.writer_name)     # 'hspy'
for d in result.diagnostics:  # lazy / manifest / scale fall-backs etc.
    print(f"[{d.severity}] {d.code}: {d.message}")
```

The output file is a standard HyperSpy `.hspy` and loads back with all
the AXIOMM metadata intact:

```python
import hyperspy.api as hs

signal = hs.load("A21_054_map.hspy")
print(signal)                                          # <Signal1D, …>
print(signal.metadata.AXIOMM.converter.reader)         # 'xrmmap_h5'
print(signal.metadata.AXIOMM.source.path)              # original .h5 path
print(signal.metadata.General.title)                   # 'A21_054_map'
print(signal.axes_manager)                             # x, y in µm; Energy in keV
```

The `AXIOMM` namespace is nested per spec §15: `converter`, `axes`,
`source`, `provenance_classification`, `diagnostics`. See the
[user guide](../tree/main/docs/user/converter.md#axiomm-metadata-layout)
for the full tree.

### Output-path resolution

If you don't pass `output_path`, `convert_file` resolves the destination
in this order (spec §11.2):

1. Explicit `output_path=...` wins.
2. Otherwise `output_dir / (input_path.stem + writer_extension)`.
3. Otherwise `input_path.with_suffix(".hspy")` (alongside the input).

### Reader auto-detection

`reader="auto"` (the default) iterates the registered readers and picks
the one whose `can_read(path)` returns `True` — resolving to
`XRMMapH5Reader` on XRM-style HDF5 and `BrukerBCFReader` on `.bcf`
files. If more than one reader accepts a file, or none do, `"auto"`
fails explicitly with `ReaderDetectionError` — it never silently
guesses; pass `reader=<name>` to disambiguate.

### Lower-level: reader + builder without the writer

If you want the HyperSpy signal in memory and want to choose what to do
with it:

```python
from axiomm.io.converters import XRMMapH5Reader, build_hyperspy_signal

payload = XRMMapH5Reader().read("example.h5")
signal = build_hyperspy_signal(payload)
# ... downstream analysis ...
```

### Handling XRM files with different HDF5 paths

XRM files from different software versions sometimes store the same
information at different paths. The reader's structure is named by an
`HDF5MapSchema`; the canonical XRM-Map layout is exported as the
`XRMMAP_H5_SCHEMA` constant. Override only the paths that changed via
`dataclasses.replace`:

```python
from dataclasses import replace
from axiomm.io.converters import (
    XRMMAP_H5_SCHEMA, XRMMapH5Reader, convert_file,
)

schema = replace(
    XRMMAP_H5_SCHEMA,
    counts_path="/some/other/path/counts",
    environ_name_path="/some/other/config/name",
)
convert_file(
    "alternative.h5", output_path="alternative.hspy",
    reader=XRMMapH5Reader(schema=schema),
)
```

When the configured counts path is missing, the reader raises
`DatasetNotFoundError` with an actionable message naming both the path
it looked at and the schema field to override.

Scientific calibration (energy scale, ROI unit interpretation,
spatial geometry) is separate — pass it via
`XRMMapH5Calibration`, e.g.

```python
from axiomm.io.converters import XRMMapH5Calibration, XRMMapH5Reader

reader = XRMMapH5Reader(
    calibration=XRMMapH5Calibration(
        energy_scale=0.005,
        roi_limit_units="channel_index",
        pixel_size_um=1.5,
    ),
)
```

See **[[Converter#calibration-resolution-precedence-modes-and-presets]]**
for the precedence ladder.

## Reading non-XRM HDF5 files via `GenericHDF5MapReader`

If your HDF5 file has the same *structure* as an XRM-Map file but
lives at different paths, you don't need a new `Reader` class — pass
an `HDF5MapSchema` to `GenericHDF5MapReader`:

```python
from axiomm.io.converters import (
    GenericHDF5MapReader, HDF5MapCalibration, HDF5MapSchema, convert_file,
)

reader = GenericHDF5MapReader(
    schema=HDF5MapSchema(
        counts_path="/scan/data/counts",
        environ_name_path="/scan/metadata/names",
        environ_value_path="/scan/metadata/values",
        beam_size_key="Beam_Size_Um",
    ),
    calibration=HDF5MapCalibration(
        energy_scale=0.005,                # keV per channel
        roi_limit_units="keV",             # explicit unit token
        pixel_size_um=1.5,                 # direct navigation scale
    ),
)
convert_file("scan.h5", output_path="scan.hspy", reader=reader)
```

The schema names **where** things live; the calibration names
**what each value means**. The two are separate so a single schema
can serve multiple instruments / generations whose calibration
constants differ. The built-in `XRMMAP_H5_SCHEMA` constant gives you the
canonical XRM-Map / Larch paths as a starting point — see
[`docs/user/converter.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/converter.md#reading-non-xrm-hdf5-files-via-generichdf5mapreader)
for the full guide, including the `dataclasses.replace`
pattern for files that diverge only in a few paths.

For files whose structure diverges from the XRM 3-D-counts +
environ + ROIs layout, write a bespoke `Reader` class instead — see
below.

## Extending AXIOMM with custom readers and writers

Third-party packages can add their own readers and writers by
declaring **entry points** in their `pyproject.toml` — no
monkey-patching, no AXIOMM source change. AXIOMM discovers them at
import time.

```toml
[project.entry-points."axiomm.readers"]
my_format = "my_pkg.readers.my_format:MyReader"

[project.entry-points."axiomm.writers"]
my_out = "my_pkg.writers.my_out:MyWriter"
```

After `pip install`-ing the plugin package alongside AXIOMM:

```python
from axiomm.io.converters import iter_readers, convert_file

[r.name for r in iter_readers()]
# -> ['xrmmap_h5', 'my_format']

convert_file("scan.myx", output_path="scan.hspy", reader="auto")
```

The full plugin-authoring guide — `Reader` / `Writer` protocols,
the tolerance policy for broken plugins, the
`load_plugins()` re-discovery helper for installs done inside a
running session — lives in
[`docs/user/converter.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/converter.md#extending-axiomm-with-custom-readers-and-writers).

## Common pitfalls

This section captures the user-facing traps that AXIOMM either guards
against or wants you to know about up front.

### x and y axis labels — fixed in AXIOMM, broken in the legacy prototype

HyperSpy reverses `axes_manager.navigation_axes` order relative to
numpy. The legacy single-file converter
(`docs/specs/_legacy/converter_prototype.py` in the repo) assigned
`navigation_axes[0].name = 'x'` thinking it was numpy axis 0; in fact
it was numpy axis 1 (`ydim` in our convention). **Any `.hspy` files
produced by the legacy script have x and y axis labels swapped.** The
data values are correct; only the labels (and any per-axis scale, if
your x and y scales differ) are wrong.

**AXIOMM's `convert_file` produces correctly-labelled outputs.** It
matches axes by `AxisSpec.index_in_array`, not by tuple position, so
the convention reversal is handled. See
**[[Converter-Architecture#known-gotcha--hyperspy-axis-reversal-vs-numpy]]**
for the full explanation and the fix path for already-generated
artefacts.

### `convert_file` never silently overwrites

By default an existing output file raises `OutputExistsError`. To
replace, pass `overwrite=True`. To leave an existing output untouched
(e.g. resuming a batch), pass `skip_existing=True` instead — that
short-circuits before reading the input.

### `lazy=True` is currently a no-op (with diagnostic)

The default `lazy=True` is accepted but the MVP reader materialises the
counts dataset eagerly into a NumPy array. The `ConversionResult`
includes a `lazy_downgraded_to_eager` diagnostic so you can see this.
True lazy execution is a future deliverable.

### ROI variant indexing on real XRM files

Real instrument XRM files store ROI limits as
`(n_rois, n_variants, 2)` (multiple ROI variants per element), not the
`(n_rois, 2)` the prototype assumed. The reader handles both shapes
natively; on the 3-D shape it picks
`limits[:, XRMMapH5Calibration.roi_variant_index, :]` (default `0`).
Override via `XRMMapH5Calibration(roi_variant_index=...)`.

## Reproducibility: the manifest sidecar

Every `convert_file` call writes a **manifest sidecar** at
`<output>.axiomm.json` next to the `.hspy` file. The manifest is a
small JSON document (schema v2) with two layers:

**Top-level — manifest about the manifest, plus at-a-glance pointers:**

- `manifest_schema_version` (`"2"` since Chunk 10)
- `axiomm_version`, `created_at` (ISO 8601 UTC)
- `input_path`, `output_path`, `reader_name`, `writer_name`
- `source_shape` (input data shape)

**Nested `axiomm_metadata` — mirrors `signal.metadata.AXIOMM` exactly:**

- `converter` — `{reader, reader_version, config}`
- `axes` — list of per-axis dicts
- `source` — `{path, reader, reader_version, input_hash}`
- `provenance_classification` — per spec §15, three buckets:
  **observed** (read from the source file), **inferred** (derived from
  observed values, e.g. axis sizes from `data.shape`), **assumed**
  (config defaults / fallbacks with no source in the file)
- `diagnostics` — structured list of every info/warning

```python
import json
from axiomm.io.converters import convert_file

result = convert_file("A21_054_map.h5", output_path="A21_054_map.hspy")

with result.manifest_path.open() as f:
    manifest = json.load(f)

# AXIOMM-specific fields live under axiomm_metadata in v2.
classification = manifest["axiomm_metadata"]["provenance_classification"]
for bucket, entries in classification.items():
    print(f"[{bucket}]")
    for e in entries:
        print(f"  - {e}")
```

Pass `manifest=False` to skip writing the sidecar (handy for quick
one-off conversions). `ConversionResult.manifest_path` is then `None`.

## Still to come

- **`convert_many`** for batch conversion (spec §11.3) — Chunk 6,
  blocked on the UX-layout decision (see **[[Roadmap]]**).
- A non-interactive **CLI** (`axiomm-convert ...`, spec §10.4) — Chunk 6,
  also blocked on the UX-layout decision.
- Optional **Tk file dialogs** and **notebook helpers** (spec §10.5–6) —
  Chunk 8, also blocked on the UX-layout decision.
- True **lazy** execution beyond an accepted-but-downgraded `lazy=True`
  flag — future.

## Design intent

The converter is intentionally split into four pluggable components so
that adding a new source format, signal backend, or output format does
not require touching the others. See **[[Converter-Architecture]]** for
the component breakdown and data flow.

## Scope boundaries

The converter is deliberately *not* trying to replace general-purpose
scientific I/O ecosystems (HyperSpy's own I/O, RosettaSciIO, etc.). It
focuses on:

- instrument-specific or project-specific readers that those ecosystems
  do not handle well;
- metadata preservation and correction;
- robust conversion into analysis-ready signal objects;
- reproducible conversion manifests for scientific provenance.
