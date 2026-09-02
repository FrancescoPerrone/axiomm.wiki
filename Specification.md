# Specification

The converter tool is being implemented against a written specification.
This page is the entry point to that specification and to the conventions
used inside it.

## Authoritative document

[`docs/specs/converter_tool_spec.md`](https://github.com/FrancescoPerrone/axiomm/blob/main/docs/specs/converter_tool_spec.md)
is the single source of truth for:

- the converter's package layout (spec §5);
- the four core components and their public APIs (spec §6 – §9);
- the UX layer (spec §10);
- the workflow orchestration entry points (spec §11);
- the reader/writer registry (spec §12);
- the exception hierarchy (spec §13);
- the logging and diagnostics policy (spec §14);
- the scientific-metadata classification rule
  (observed / inferred / assumed) (spec §15);
- the memory and large-data policy (spec §16);
- the XRM-map conversion defaults (spec §17);
- the packaging requirements (spec §19);
- the testing requirements (spec §20);
- the documentation requirements (spec §21);
- the implementation phases (spec §23);
- the acceptance criteria (spec §24).

If anything in the codebase disagrees with the spec, the spec wins — the
codebase is wrong and should be reconciled. The exception is
**[[Roadmap]]** ordering, which is allowed to evolve.

## Scope of the spec

The specification covers the **converter tool only**, not AXIOMM as a
whole. The wider AXIOMM scope will get its own specifications as it is
defined by the author.

## Important open question recorded in the spec

> §17 — The values `40.96 / 4096`, `500 / xdim`, and ROI-limit division by
> `100` must be justified, parameterised, or extracted from metadata
> before public release. They should not remain hidden constants.

This is a scientific judgement, not a coding decision; it stays open
until the author resolves it.

## Licence-header inconsistency in the prototype

Spec §18 marks the legacy prototype's licence header as a release blocker
(it claims MIT but contains a non-MIT clause). The new package is
licensed under **PolyForm Noncommercial 1.0.0** and does not carry the
prototype's header. The legacy prototype is preserved at
[`docs/specs/_legacy/`](https://github.com/FrancescoPerrone/axiomm/tree/main/docs/specs/_legacy)
for reference only.
