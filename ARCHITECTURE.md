# Architecture

## Decision

SimpleEnglish Next uses a two-contour architecture.

## Public Contour

Repository name: `simpleenglish-next`

Purpose:

- Open source product
- Controlled technical language engine
- Rule registry
- Adapter compiler
- Validator
- Repair workflow
- Benchmark suite
- Release pipeline

Public code must not depend on private code, private data, private profiles, or
private orchestration rules.

## Private Contour

Repository name: `simpleenglish-next-private`

Purpose:

- Research extensions
- Experiments
- Policy graph work
- Model routing
- Internal profiles
- Governance extensions

The private repository is not a fork. It uses the public repository as a
dependency.

## Boundary Rules

- Public must remain buildable without private artifacts.
- Public interfaces can change only through ADR and task approval.
- Private work can propose changes, but public acceptance requires a public
task.
- Release artifacts come only from the public repository.
- Evidence records live in Google Drive and reference immutable Git SHAs.

## Initial Module Map

PHASE 00 defines the baseline and imports no new product code.

Future public modules:

- `rules`: controlled-language rule registry.
- `adapters`: format and harness adapters.
- `validator`: deterministic validation engine.
- `repair`: repair plan and rewrite support.
- `benchmarks`: benchmark cases and reports.

