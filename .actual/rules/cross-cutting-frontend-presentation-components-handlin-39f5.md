---
version: 2
name: cross-cutting-frontend-presentation-components-handlin-39f5
description: "Sonner Toast Notification and Client-Side Error Logging Pattern: Frontend Presentation Components Handling Asynchronous Operations"
metadata:
  actual:
    adr_id: 39f532a3-48d7-425b-90f2-d86128018f54
    status: accepted
    candidate_group_id: 46d509d9-d114-4c70-8ab2-f916514b8fed
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - components/**
      - context/**
      - ee/features/**
      - ee/stripe/**
      - lib/**
---

# Sonner Toast Notification and Client-Side Error Logging Pattern: Frontend Presentation Components Handling Asynchronous Operations

Scope: applies to `app/**`, `components/**`, `context/**`, `ee/features/**`, `ee/stripe/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All interactive user interface components, form controllers, modal dialogs, and client-side data mutation routines.
- Client-rendered views requiring asynchronous operational feedback for user-initiated actions.

### Rules

- **R-39F532A3-001** MUST: Frontend presentation components handling asynchronous operations and user mutations MUST use Sonner via toast.error to display operational errors and failure notifications.

### Verify

- Discover and execute the repository static analysis and linting scripts to verify compliance with client-side error notification conventions.
- Discover and run the project test suite covering user interface components to validate toast error invocation upon mutation failure.

**Accept when:**

- Static analysis passes with zero violations regarding client-side error presentation across interactive components.
- Component tests verify that simulated API and validation failures trigger toast error notifications with appropriate messaging.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Automated static analysis checks executed during continuous integration.
- Verified by: Peer code review of pull requests introducing new client-side interactive workflows and mutation handlers.
- Violation handling: Pull requests containing unhandled client mutation rejections or non-standard notification mechanisms are blocked until aligned with toast error standards.
- Exception process: Submit an architectural exception request detailing specific technical constraints that prevent the use of standard toast error notifications.
- Exception process: Exceptions require approval from the frontend architecture lead prior to merging non-standard notification flows.
</enforcement>
