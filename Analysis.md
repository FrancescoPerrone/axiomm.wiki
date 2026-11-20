# Analysis tools

The `axiomm.analysis` package is a suite of small, independent tools for
turning a converted spectrum-image signal into decomposition, clustering,
per-line intensities, and quantitative composition. Each tool is **usable
on its own**, and they are **tied together by a one-call front door**,
`axiomm.Pipeline`.

The full usage guide, with a runnable example and its real output for every
tool, lives in the repository:
**[`docs/user/analysis.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/analysis.md)**.
This page is a short orientation.

> 🔬 **Quantification & mineral matching are exploratory and under scientific
> recalibration.** A real-data run found a Ba Lα / Ti Kα line-overlap artifact (now
> detected and handled) and the matcher now abstains when a candidate cannot explain
> the observed composition. Quantification is an *uncorrected theoretical* estimate;
> matches are *candidate rankings, not validated identifications*. Some phases need
> **multi-energy acquisition** (planned, optional). See the
> [Roadmap](https://github.com/FrancescoPerrone/axiomm/wiki/Roadmap).

## Start here — the pipeline

You usually do not need to wire the tools together yourself:

```python
from axiomm import Pipeline

result = Pipeline().run("map.bcf")               # clusters + mean spectra
result = Pipeline(beam_energy_kev=20).run("map.bcf")   # + mineral identification

print(result.summary())
result.clusters      # one plain row per mineral group
result.phase_map     # per-pixel mineral name (when minerals ran)
result.report_html("report.html")    # one self-contained, shareable HTML report
result.save("out/")  # a self-describing folder you can reload
```

It runs the whole chain and **skips honestly** — no beam energy or
reference means it stops after clustering; a cluster whose chemistry is
outside the reference library comes back `"unresolved"` rather than
mislabelled. How a cluster becomes a label is a **classification policy**
you choose (`classification=`), kept separate from the matching evidence:
by default it names a specific species only when the match is clear, the
mineral **family** when species discrimination isn't supported, and
**`unresolved`** when the evidence is too weak. Runnable demo:
[`examples/pipeline_quickstart.py`](https://github.com/FrancescoPerrone/axiomm/blob/main/examples/pipeline_quickstart.py).
The individual tools below are for running or tuning a single stage.

## Install

```bash
python -m pip install -e ".[analysis,quant]"
```

`analysis` adds scikit-learn (decomposition, clustering — GMM and HDBSCAN);
`umap` adds the UMAP backend; `quant` adds xraylib (theoretical k-factors).
numpy is core. Optional libraries are imported lazily.

## Tools available today

| Tool | Module | Does |
|------|--------|------|
| Decomposition | `axiomm.analysis.decomposition` | PCA (or UMAP) of a spectrum-image → components / embedding + loadings |
| Clustering | `axiomm.analysis.clustering` | GMM or HDBSCAN clustering of loadings; per-cluster mean spectra |
| Peak identification | `axiomm.analysis.peaks` | Background-subtracted net intensity per element line |
| Mineralogy reference | `axiomm.analysis.mineralogy` | Provenance-tagged mineral library + element data |
| k-factors | `axiomm.analysis.quant` | Theoretical Cliff-Lorimer k-factors (xraylib) |
| Quantification | `axiomm.analysis.quant` | Net intensities + k-factors → element & oxide wt% |
| Reporting | `axiomm.analysis.reporting` | Self-contained HTML report of a run + an auto-generated workflow figure |

Every result object carries `provenance` (tool, backend, parameters) and
`diagnostics` (structured warnings/notes).

## Reporting a run

A finished run turns into a **single self-contained HTML report** — spectra
with identified peak lines, the phase map, cluster tables, and (when the
reduction kept ≥2 components) a reduction-embedding scatter coloured by cluster.
Sections are conditional: a stage that did not run contributes nothing.

```python
result.report_html("report.html")      # one shareable file; refuses to overwrite
result.workflow_html("workflow.html")  # the tools used, and how they connect
```

Both refuse to overwrite an existing file unless `overwrite=True`. See the
[full guide](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/analysis.md#9-reporting--axiommanalysisreporting)
for the headless `render_report` form and the on-demand 3-D embedding viewer.

## Example — peak net intensity

```python
import numpy as np
from axiomm.io.converters.models import AxisSpec
from axiomm.analysis.peaks import NetIntensityMeasurer

spectrum = np.full(1000, 10.0)   # flat background = 10 counts/channel
spectrum[638:643] += 20.0        # a peak of 100 net counts near 6.40 keV
energy_axis = AxisSpec("Energy", "signal", 1000, units="keV", scale=0.01, offset=0.0)

pset = NetIntensityMeasurer().measure(spectrum, energy_axis, {"Fe": 6.40, "Si": 1.74})
print(pset.net_by_label())
```

```text
{'Fe': 100.0, 'Si': 0.0}
```

## Example — Cliff-Lorimer quantification

```python
from axiomm.analysis.mineralogy import MINERALOGY_DEFAULT_V1 as REF
from axiomm.analysis.quant import compute_k_factors, quantify

# theoretical k-factors for the cations, relative to Si, at 18 keV
cations = [REF.elements[s] for s in ["Si", "Fe", "Al", "Ca"]]
kf = compute_k_factors(cations, excitation_kev=18.0, reference="Si")

# a synthetic spectrum with Si, Al, Fe lines, measured then quantified
import numpy as np
from axiomm.analysis.peaks import NetIntensityMeasurer
from axiomm.io.converters.models import AxisSpec
axis = AxisSpec("Energy", "signal", 1000, units="keV", scale=0.01, offset=0.0)
spec = np.full(1000, 5.0)
for center, area in [(1.740, 300.0), (1.486, 200.0), (6.404, 100.0)]:
    i = int(round(center / 0.01)); spec[i-2:i+3] += area / 5.0
lines = {s: REF.elements[s].line_energy_kev for s in ["Si", "Al", "Fe", "Ca"]}
peaks = NetIntensityMeasurer().measure(spec, axis, lines)

qr = quantify(peaks, kf, [REF.elements[s] for s in ["O", "Si", "Fe", "Al", "Ca"]])
print({k: round(v, 1) for k, v in qr.wt_percent_oxide.items()})
```

```text
{'SiO2': 50.1, 'FeO': 0.3, 'Al2O3': 49.6}
```

> The raw Cliff-Lorimer numbers are not automatically a validated phase
> composition: a GMM cluster mean can pool mixed pixels, and low-count
> elements are unreliable. Distinguishing quantitative from
> exploratory-only results — and flagging elements *below the
> quantification limit* — is what the reliability gate
> (`assess_reliability`) does; see the full guide.

See **[`docs/user/analysis.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/user/analysis.md)**
for every tool, its payload structure, and the file adapters.
