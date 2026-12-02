---
version: 2
name: cross-cutting-before-implementing-updating-features-th-aef6
description: "OpenAI Client Module for Vector Store and File Ingestion: Before Implementing Updating Features That Interact"
metadata:
  actual:
    adr_id: aef66186-f9ef-4061-be30-ab54c82e8fec
    status: accepted
    candidate_group_id: e6aeed5d-6538-4d6e-82c9-7e4f0c20748f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/ai/lib/**
---

# OpenAI Client Module for Vector Store and File Ingestion: Before Implementing Updating Features That Interact

Scope: applies to `ee/features/ai/lib/**`.

These rules are ALWAYS ACTIVE for:
- All document processing workers, background ingestion triggers, and vector store lifecycle management services handling AI indexing.
- All internal services orchestrating OpenAI vector stores and assistant file uploads.

### Rules

- **R-AEF66186-001** MUST: Before implementing or updating features that interact with the external AI client library, the consumer MUST inspect the repository lock artifact to determine the exact resolved dependency version and confirm API compatibility against official version documentation.

### Verify

- echo "Discover project manifest and run unit and integration test suites for AI file processing and vector store modules"
- echo "Discover project linter and static analyzer configuration and verify that all external AI client imports use the centralized client module"

**Accept when:**

- All discovered automated tests for document processing and vector store operations pass without failure.
- Static analysis confirms that no service or worker instantiates unauthorized direct client instances bypassing the centralized module.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis and linting rules in continuous integration pipelines.
- Verified by: Mandatory peer code review for any changes introducing AI client imports or vector store interactions.
- Violation handling: Automated continuous integration checks reject pull requests containing direct third-party client instantiations or unapproved vector store patterns.
- Violation handling: Engineers must refactor non-compliant implementations to import from the centralized module prior to merge approval.
- Exception process: Submit an architectural review request outlining the specialized API requirement, security review approval, and fallback strategy.
</enforcement>
