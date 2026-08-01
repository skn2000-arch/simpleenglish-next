# ADR-0001: Two-Contour Architecture

Status: Accepted

Date: 2026-08-01

## Context

SimpleEnglish Next must grow from the public AminBlg/SimpleEnglish project
without becoming an uncontrolled fork.

The project needs an open product path and a private research path.

## Decision

Use two repositories:

- `simpleenglish-next` for public product code and releases.
- `simpleenglish-next-private` for private research and extensions.

The private repository can depend on the public repository. The public
repository must not depend on private assets.

## Consequences

- Public releases remain reproducible.
- Private experiments cannot leak into the public build by dependency.
- Every architecture change requires a new ADR or an ADR revision.
- Evidence must reference Git SHAs and Drive records.

