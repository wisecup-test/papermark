---
version: 2
name: cross-cutting-engineers-inspect-repository-lock-artifa-0828
description: "tus-js-client Resumable Upload Integration: Engineers Inspect Repository Lock Artifact Determine"
metadata:
  actual:
    adr_id: 0828a695-6ce1-4790-ab12-0da2857788c2
    status: accepted
    candidate_group_id: 8dd60a20-82ed-4a35-a07e-380cd783bc70
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - components/ai-elements/**
      - lib/files/**
---

# tus-js-client Resumable Upload Integration: Engineers Inspect Repository Lock Artifact Determine

Scope: applies to `components/ai-elements/**`, `lib/files/**`.

These rules are ALWAYS ACTIVE for:
- Client-side modules initiating file transfers to remote ingestion endpoints.
- Components and utilities requiring resumable upload session management and network interruption recovery.

### Rules

- **R-0828A695-001** MUST: Engineers MUST inspect the repository lock artifact to determine the exact installed version of tus-js-client before authoring or modifying file upload routines.

### Verify

- Discover and run the project static analysis and linting verification scripts to validate client upload call patterns.
- Discover and execute the project automated test suite covering upload integration and file transfer flows.

**Accept when:**

- Static analysis confirms that file upload routines instantiate tus-js-client and initiate transfers through its standard lifecycle execution methods.
- Automated tests verify that upload retry handlers and session metadata queries execute without unhandled rejections during simulated interruptions.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in continuous integration pipelines
- Verified by: Peer code review verification of file upload interfaces and client lifecycle hooks
- Violation handling: Pull requests introducing non-standard upload clients or omitting retry handling are blocked from merging.
- Violation handling: Flagged non-compliant upload routines require refactoring to comply with the standard client interface.
- Exception process: Submit an architectural review request outlining technical constraints that preclude resumable client protocol adoption.
- Exception process: Obtain formal approval from the technical lead and record the exception justification within the module documentation.
</enforcement>
