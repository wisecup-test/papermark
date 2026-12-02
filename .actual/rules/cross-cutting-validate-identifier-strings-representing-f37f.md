---
version: 2
name: cross-cutting-validate-identifier-strings-representing-f37f
description: "Zod Schema Definition and Runtime Validation Library Adoption: Validate Identifier Strings Representing Entity References"
metadata:
  actual:
    adr_id: f37f0fe3-bb1f-4dfe-b8ef-05980e25671f
    status: accepted
    candidate_group_id: 32ee2ec8-1cd7-46ee-82ea-a8ef2132673a
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/datarooms/groups/**
      - components/documents/annotations/**
      - components/folders/**
      - components/links/link-sheet/watermark-panel/**
      - ee/features/**
      - ee/limits/**
      - lib/auth/**
      - lib/documents/**
---

# Zod Schema Definition and Runtime Validation Library Adoption: Validate Identifier Strings Representing Entity References

Scope: applies to `app/**`, `components/datarooms/groups/**`, `components/documents/annotations/**`, `components/folders/**`, `components/links/link-sheet/watermark-panel/**`, `ee/features/**`, `ee/limits/**`, `lib/auth/**`, `lib/documents/**`.

These rules are ALWAYS ACTIVE for:
- All API route handlers consuming request bodies, search parameters, or path variables.
- All webhook handlers processing incoming payloads from external third-party services.
- All client-side form submissions and user input dialogs before dispatching network requests.
- All shared domain entity schemas and limit configurations parsed from stored configurations.

### Rules

- **R-F37F0FE3-001** MUST: MUST validate identifier strings representing entity references using specific format validators such as cuid validators on string schemas before passing identifiers to data access layers.

### Verify

- Discover and execute the repository type-checking script to ensure all Zod schema definitions and inferred types align across module boundaries.
- Discover and run the project test suite covering API route validation and form schema parsers to verify rejection of invalid inputs.
- Search the codebase using the repository static analysis tools to verify that all boundary handlers invoke schema parsing before downstream operations.

**Accept when:**

- All boundary handlers and API routes validate incoming data structures against declared Zod schemas using safeParse or parse.
- Static type checking passes with zero type errors between inferred Zod schema outputs and downstream function contracts.
- Automated test suites asserting schema validation success and input error reporting pass cleanly.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks in the continuous integration pipeline that detect unvalidated boundary inputs.
- Verified by: Peer architectural review on pull requests introducing or modifying API routes, webhook receivers, or data entry forms.
- Violation handling: Pull requests lacking required boundary schema validation are blocked from merging until compliant schemas are introduced.
- Violation handling: Boundary requests failing schema validation in runtime environments are rejected with structured error responses before reaching downstream layers.
- Exception process: Requests to bypass boundary validation must be submitted through architecture review with explicit rationale documented in the module header.
- Exception process: Temporary exceptions must define an issue tracking remediation and migration to standard schema validation.
</enforcement>
