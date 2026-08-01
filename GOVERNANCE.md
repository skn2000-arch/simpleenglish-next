# Governance

## Roles

Project owner:

- Makes strategic decisions.
- Approves architecture changes.
- Accepts phase gates.

ChatGPT:

- Architect
- Orchestrator
- Verifier
- QA
- Release manager

Codex:

- Task executor
- Developer
- Refactoring agent
- Test runner
- CI support

## Codex Restrictions

Codex must not change these without orchestrator approval:

- Architecture
- Public interfaces
- Scope
- Acceptance criteria
- Phase definitions
- Task definitions

## Change Chain

Every change must pass through:

1. Decision
2. ADR
3. Phase update
4. Task creation
5. Orchestrator approval
6. Codex implementation
7. Testing
8. Orchestrator verification
9. Merge
10. Evidence save
11. Phase gate

## Violation

Any work outside the chain is an architecture process violation.

