---
version: 2
name: cross-cutting-document-processing-vector-store-managem-f181
description: "OpenAI Client Module for Vector Store and File Ingestion: Document Processing Vector Store Management Workflows"
metadata:
  actual:
    adr_id: f181b39f-61e6-45fa-b159-516a67b27517
    status: accepted
    candidate_group_id: e6aeed5d-6538-4d6e-82c9-7e4f0c20748f
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - ee/features/ai/lib/**
---

# OpenAI Client Module for Vector Store and File Ingestion: Document Processing Vector Store Management Workflows

Scope: applies to `ee/features/ai/lib/**`.

These rules are ALWAYS ACTIVE for:
- All document processing workers, background ingestion triggers, and vector store lifecycle management services handling AI indexing.
- All internal services orchestrating OpenAI vector stores and assistant file uploads.

### Rules

- **R-F181B39F-001** MUST: All AI document processing and vector store management workflows MUST route API operations through the centralized internal OpenAI client module rather than instantiating direct external client instances.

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
