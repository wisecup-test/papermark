---
version: 2
name: cross-cutting-handlers-inspect-safeparse-result-abort-49df
description: "Adoption of Zod for Workflow API Request Validation: Handlers Inspect Safeparse Result Abort Execution"
metadata:
  actual:
    adr_id: 49df9bd7-df2e-4c8e-8119-3cada54420f2
    status: accepted
    candidate_group_id: e38168fc-727e-4d23-81af-a8fd91277f30
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
---

# Adoption of Zod for Workflow API Request Validation: Handlers Inspect Safeparse Result Abort Execution

Scope: applies to `app/**`.

These rules are ALWAYS ACTIVE for:
- API route handlers accepting request bodies, route parameters, or query parameters for workflow operations.

### Rules

- **R-49DF9BD7-001** MUST: Handlers MUST inspect the safeParse result and abort execution with an appropriate client error response when validation fails.

### Verify

- Discover and execute the project test suite to confirm that valid payloads are accepted and invalid inputs are rejected with appropriate error responses.
- Discover and execute the repository static analysis and type verification scripts to verify that schema contracts match route handler types.

**Accept when:**

- All route handlers validate parameters and payloads with schema parsers prior to executing domain logic.
- Validation failures produce deterministic error responses and pass all automated test suites without type errors.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated test suites executed during continuous integration validating schema adherence and error responses.
- Verified by: Peer code review verifying that all route handlers parse input before executing database queries.
- Violation handling: Pull requests that extract request parameters or bodies without schema parsing will be blocked from merging.
- Exception process: Exceptions require an architectural waiver documented in the change request and approved by the lead architect.
</enforcement>
