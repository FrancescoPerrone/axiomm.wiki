# Development

This page documents how AXIOMM is developed: environment, test commands,
the chunk-based workflow, and the hard constraints contributors honour.

## Local setup

AXIOMM requires Python **3.10+**.

```bash
git clone git@github.com:FrancescoPerrone/axiomm.git
cd axiomm
python -m pip install -e ".[dev]"
```

For the HDF5 reader and the HyperSpy backend (the first concrete reader/
builder pair, once those chunks land), add the relevant extras:

```bash
python -m pip install -e ".[dev,hdf5,hyperspy]"
# or
python -m pip install -e ".[dev,all]"
```

## Running the tests

```bash
pytest
```

`pyproject.toml` configures pytest with `pythonpath = ["src"]`, so `pytest`
also works from a clean checkout without `pip install -e .`.

## Building the documentation

The user guide and the auto-generated Python API reference are built
with Sphinx (`docs/conf.py`). Install the docs extra and run:

```bash
python -m pip install -e ".[docs]"
cd docs
make html
# open _build/html/index.html
```

Two CI paths build and (optionally) publish the same docs:

- `.github/workflows/docs.yml` — builds on every push to `main` and
  every pull request. Deploys to GitHub Pages on pushes to `main`
  once Pages is enabled (`Settings → Pages → Source: GitHub Actions`).
  Private repos require GitHub Pro / Team / Enterprise for Pages.
- `.readthedocs.yaml` — config for Read the Docs. Sign in at
  readthedocs.org, import the repo, and RTD reads the config
  automatically.

## Chunk-based workflow

Each chunk:

1. Has explicit acceptance criteria.
2. Ends with `pytest` green.
3. Ends with a clean conventional commit.
4. Ends with the project status recorded.
5. Then the work pauses and hands back.

Never start two chunks in one session without explicit confirmation. This
makes it possible to pause development and resume in a new session by
reading the current status and the specification.

## Hard constraints

These are enforced for every contribution:

- **AXIOMM is a Python package for spectroscopy.** Do not describe it more
  broadly in code, docs, commit messages, or this wiki without explicit
  authorisation. Under-describing is better than inventing scope.
- **The converter is a tool inside AXIOMM, not its purpose.** Always frame
  it as one of AXIOMM's utilities.
- **Headless core, UX on top.** The four core converter components never
  import Tkinter, never call `input()`, never print on import, never open
  windows. UX adapters wrap the core; the core never imports UX.
- **Default to generality.** Add or honour a protocol/ABC when introducing
  a new reader, builder, or writer. HyperSpy is one possible backend;
  HDF5 is one possible format. Neither is an assumption baked into the
  package.
- **Preserve current XRM-map conversion defaults** but expose them as
  configuration rather than hidden magic numbers (spec §17, §24 #13).
- **Scientific-data safety.** Never silently overwrite outputs. Never
  raise a generic `Exception` from a public function. Missing optional
  metadata is a diagnostic, not a crash. Missing required metadata is an
  explicit, named exception.

## Where to look in the repo

- [`docs/specs/converter_tool_spec.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/specs/converter_tool_spec.md)
  — the authoritative specification for the converter tool.
- [`docs/specs/_legacy/`](https://github.com/FrancescoPerrone/axiomm/tree/main/docs/specs/_legacy)
  — the original prototype (reference only; not the implementation).
