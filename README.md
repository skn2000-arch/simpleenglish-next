# SimpleEnglish Next

SimpleEnglish Next is a controlled technical language engine project based on
the public ideas and MIT license boundary of
[AminBlg/SimpleEnglish](https://github.com/AminBlg/SimpleEnglish).

This repository is the public product contour. It is not a fork. It will hold
code, tests, validators, repair tools, adapters, benchmarks, release artifacts,
and public documentation.

The private research contour is `simpleenglish-next-private`. It must not be a
dependency of this repository. Private work can depend on this public product.

## Status

TASK_000 is the project initialization task. Its output is an engineering
platform, not product code.

The next allowed work item is PHASE 00 / Baseline.

## Source Of Truth

GitHub is authoritative for:

- Code
- Tests
- Schemas
- Release source
- CI

Google Drive is authoritative for:

- Architecture decisions
- Phase and task registries
- Governance records
- Research notes
- Benchmark evidence
- Release evidence
- Backup evidence

## Development Rule

No code change is allowed without this chain:

Decision -> ADR -> Phase update -> Task -> Orchestrator approval -> Codex
implementation -> Test -> Orchestrator verification -> Merge -> Evidence ->
Phase gate.

