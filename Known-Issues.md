# Known issues and common pitfalls

The user-facing traps across AXIOMM. Some are bugs in *external*
artefacts (the legacy prototype's outputs); some are deliberate
forward-compatibility no-ops in the current MVP; some are domain
footguns AXIOMM guards against on your behalf but wants you to
understand. Read this before debugging surprising behaviour.

For the canonical, deeper version of this page see the
[Known issues](../tree/main/docs/user/known_issues.md) document in
`docs/user/` — it ships with the source and will be published to a
generated documentation site as the project matures.

## Legacy prototype: silently swapped x and y axis labels

`docs/specs/_legacy/converter_prototype.py` assigned axis names by
tuple position to `axes_manager.navigation_axes[0/1]`. HyperSpy
reverses navigation-axes order vs. numpy within each role group, so
the assignment hit the *wrong* axes. **Any `.hspy` file produced by
the legacy prototype has x and y axis labels swapped.** Data values
are correct; only the labels (and per-axis scales when x and y
differ) are wrong.

**Fix:** re-run the new converter on the original `.h5`:

```python
from axiomm.io.converters import convert_file

convert_file(
    input_path="A21_054_map.h5",
    output_path="A21_054_map.hspy",
    reader="xrmmap_h5",
    overwrite=True,
)
```

The new `HyperSpyBuilder` matches by `AxisSpec.index_in_array`, not
tuple position. Full convention table at
**[[Converter-Architecture#known-gotcha--hyperspy-axis-reversal-vs-numpy]]**.

## ROI variant selection on real XRM files

Real instrument files store ROI limits as `(n_rois, n_variants, 2)`
(multiple ROI variants per element — likely per detector or per fit
pass), not the `(n_rois, 2)` the prototype expected. **As of Chunk 9
the reader handles this natively.** It picks
`limits[:, XRMMapH5Calibration.roi_variant_index, :]` (default `0`);
set the field to extract a different variant:

```python
from axiomm.io.converters import (
    XRMMapH5Calibration, XRMMapH5Reader, convert_file,
)

reader = XRMMapH5Reader(
    calibration=XRMMapH5Calibration(roi_variant_index=3),
)
convert_file("input.h5", output_path="out.hspy", reader=reader)
```

If the index is out of bounds for the file's variant axis the reader
emits a `roi_variant_out_of_bounds` diagnostic and skips ROI
extraction (with a message naming the available range). Files with
the 2-D `(n_rois, 2)` shape continue to work unchanged.

## `lazy=True` currently downgrades to eager

The MVP reader materialises the counts dataset into a NumPy array
regardless of `lazy=True`. A `lazy_downgraded_to_eager` diagnostic
records it. Pass `lazy=False` to silence the diagnostic. True lazy
support is a future deliverable.

## Migrating from the flat AXIOMM metadata / manifest v1

**Scope.** Any code written against AXIOMM pre-Chunk-10 that reads
`signal.metadata.AXIOMM.reader`, `signal.metadata.AXIOMM.provenance.*`,
or top-level manifest fields like `manifest["axes_summary"]` /
`manifest["config_used"]` / `manifest["diagnostics"]` /
`manifest["provenance_classification"]`.

**Cause.** Chunk 10 restructured `signal.metadata.AXIOMM` into the
nested layout suggested by spec §15
(`converter` / `axes` / `source` / `provenance_classification` /
`diagnostics`) and bumped the manifest schema to `"2"` so the manifest
mirrors that layout under `axiomm_metadata`. v1 → v2 is breaking by
design; AXIOMM is pre-alpha.

**Mapping (in-memory):**

- `signal.metadata.AXIOMM.reader` → `signal.metadata.AXIOMM.converter.reader`
- `signal.metadata.AXIOMM.reader_version` → `signal.metadata.AXIOMM.converter.reader_version`
- `signal.metadata.AXIOMM.config` → `signal.metadata.AXIOMM.converter.config`
- `signal.metadata.AXIOMM.provenance.path` → `signal.metadata.AXIOMM.source.path`
- `signal.metadata.AXIOMM.provenance.reader` → `signal.metadata.AXIOMM.source.reader`
- `signal.metadata.AXIOMM.diagnostics` → unchanged
- `signal.metadata.AXIOMM.provenance_classification` → unchanged

**Mapping (manifest):**

- `manifest["axes_summary"]` → `manifest["axiomm_metadata"]["axes"]`
- `manifest["config_used"]` → `manifest["axiomm_metadata"]["converter"]["config"]`
- `manifest["diagnostics"]` → `manifest["axiomm_metadata"]["diagnostics"]`
- `manifest["provenance_classification"]` → `manifest["axiomm_metadata"]["provenance_classification"]`
- `manifest["reader_name"]`, `manifest["source_shape"]`, `manifest["input_path"]`, `manifest["output_path"]` → unchanged at top level

**Fix path.** Update attribute paths as per the table. For code reading
manifests, gate on `manifest["manifest_schema_version"]`. AXIOMM does
not ship a v1→v2 migrator at runtime — old `.hspy` and `.axiomm.json`
files keep the old layout baked in. Re-run the converter on the
original `.h5` input to regenerate v2 outputs. See
[`docs/user/known_issues.md`](../tree/main/docs/user/known_issues.md)
for the full migration entry.

## `convert_file` refuses to overwrite by default

By design (spec §9.7). An existing output raises `OutputExistsError`
with a message naming both the path and the flag to pass. Use
`overwrite=True` to replace; `skip_existing=True` to short-circuit
before reading.

## Calibration provenance and modes (Phase 4)

As of Phase 4 the converter resolves every scientific calibration
value through a **named ladder** — `source_metadata` → `user_config`
→ `legacy_preset` → `inferred` → `unknown` — and stamps the
provenance on `signal.metadata.AXIOMM.calibration` and on the
manifest sidecar. The active `ConversionMode` controls which steps
are allowed and at what diagnostic severity. **The default since
Chunk 18 is `generic`**: preset fallback is still applied but at
*warning* severity. Switch to `legacy` for quiet conversions on
the inherited APS 13-ID-E dataset, or to `strict` to refuse every
fallback and raise `CalibrationUnresolvedError`.

Two specific footguns worth knowing:

1. **The historic `roi_limit_scale = 0.01` was a channel→keV
   conversion, not a centi-keV unit scale.** For the inherited
   dataset, `/xrmmap/config/rois/limits` stores MCA channel
   indices; the `0.01` multiplier matches `mca_calib/slope`. The
   converter now takes an explicit `roi_limit_units` token
   (`"centi_keV"` / `"keV"` / `"channel_index"`); the legacy
   preset is `"channel_index"`. If your XRM files genuinely store
   centi-keV integers (or keV floats), pass the right token
   explicitly via `XRMMapH5Calibration(roi_limit_units=...)`.
2. **`fallback_field_width_um = 500.0` was scan-field extent, not
   beam size** — the inherited dataset's draft paper records a
   2 × 2 µm XRF beam. The field was renamed to
   `legacy_field_width_um`. Explicit-geometry overrides on the
   calibration (`pixel_size_um`, `field_width_um`,
   `field_height_um`) now give users a clean way to supply their
   own spatial calibration without misnamed fallbacks.

See **[[Converter]]** for the precedence table, the unit-conditional
ROI formula, and worked examples; see the user guide at
[`docs/user/converter.md`](../tree/main/docs/user/converter.md#calibration-resolution-precedence-modes-and-presets)
for the full canonical version.

## Rule for contributors

Any code that writes
`signal.axes_manager.navigation_axes[i].name = ...` (or `.scale`,
`.units`) by tuple position is a likely re-occurrence of the legacy
bug. Map by `index_in_array` instead — see
`axiomm.io.converters.signals.hyperspy_builder` for the reference
implementation.
