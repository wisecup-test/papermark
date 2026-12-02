---
version: 2
name: cross-cutting-client-side-mutation-failure-handlers-9fa6
description: "Sonner Toast Notification and Client-Side Error Logging Pattern: Client Side Mutation Failure Handlers Pass"
metadata:
  actual:
    adr_id: 9fa63438-3d7f-4e91-a768-5f17cf67c4f9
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

# Sonner Toast Notification and Client-Side Error Logging Pattern: Client Side Mutation Failure Handlers Pass

Scope: applies to `app/**`, `components/**`, `context/**`, `ee/features/**`, `ee/stripe/**`, `lib/**`.

These rules are ALWAYS ACTIVE for:
- All interactive user interface components, form controllers, modal dialogs, and client-side data mutation routines.
- Client-rendered views requiring asynchronous operational feedback for user-initiated actions.

### Rules

- **R-9FA63438-001** MUST: Client-side mutation failure handlers MUST pass a descriptive, human-readable error message to toast.error rather than allowing unhandled promise rejections.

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
