---
version: 2
name: 39f532a3-48d7-425b-90f2-d86128018f54-sonner-toast-notification-and-client-side-error-logging-pattern-frontend-presentation-components-handling-asynchronous-operations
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

Date: 2025-05-18
Deciders: Detection Pipeline (automated)

## Scope Paths

Root: `.` (whole repository)

Applies to:
- `app/**`
- `components/**`
- `context/**`
- `ee/features/**`
- `ee/stripe/**`
- `lib/**`

## Context

- Interactive client-side components frequently execute asynchronous mutations and form submissions that can fail due to network interruptions, validation errors, or downstream service exceptions.
- User interfaces require consistent, non-blocking visual feedback to inform users of operational failures without disrupting ongoing workflows or triggering full-page crashes.
- Static analysis across client-side modules demonstrates widespread reliance on Sonner toast error notifications to surface operational failure events at user interaction boundaries.

## Problem Statement

Client-side interactive components requiring asynchronous API communication lack a unified, non-blocking operational error presentation mechanism, risking unhandled promise rejections, inconsistent user feedback, and silent workflow failures across the interface.

## Decision

- **R-39F532A3-001** MUST: Frontend presentation components handling asynchronous operations and user mutations MUST use Sonner via toast.error to display operational errors and failure notifications.

## Policy Block

In scope:

- All interactive user interface components, form controllers, modal dialogs, and client-side data mutation routines.
- Client-rendered views requiring asynchronous operational feedback for user-initiated actions.

Out of scope:

- Server-side API handlers, background task workers, database access layers, and operational diagnostic logging operating outside the browser environment.

## Rationale

- Sonner provides lightweight, accessible, and non-blocking toast notifications that integrate cleanly with modern component lifecycles.
- Standardizing on toast.error for asynchronous interaction failures establishes a consistent user experience while preserving operational visibility during client-side failures.
- Distinguishing client notification patterns from server-side diagnostic logging prevents sensitive internal stack traces from leaking directly to end-user interfaces.

## Consequences

Positive:

- Provides immediate, non-blocking visual feedback to users when asynchronous mutations or client-side validations fail.
- Standardizes client-tier error reporting and notification behavior across dialogs, forms, and interactive views.
- Decouples user-facing presentation feedback from background diagnostic and server-side logging concerns.

Negative:

- Requires client bundles to package external toast notification dependencies and maintain root-level provider components.
- Does not automatically stream client-side error states to remote telemetry pipelines without explicit reporting integration.

## Alternatives

- Native browser alert dialogues for client-side operational error reporting (rejected)
  Rejected because: Native browser alert dialogues block the main execution thread, degrade user experience, and offer no styling customization or non-blocking notification queues.
  When valid: Valid only in minimal standalone diagnostic prototypes where external presentation dependencies cannot be loaded.
- Custom in-house toast notification state manager (rejected)
  Rejected because: Implementing a proprietary notification management system incurs maintenance overhead and duplicate engineering effort for capabilities already solved by adopted libraries.
  When valid: Valid when specialized enterprise accessibility or styling requirements strictly prohibit external UI dependencies.

## Risks

- Over-reliance on client toasts may conceal operational errors from backend telemetry pipelines if client exceptions are not forwarded to telemetry services.
  Mitigation: Combine toast error dispatching with client telemetry capture for critical business transaction failures.
  Owner: engineering team
- Inconsistent error payload extraction could inadvertently expose raw backend details or unformatted error objects through toast notifications.
  Mitigation: Enforce error response parsing utilities that sanitize backend errors before feeding them to toast error notifications.
  Owner: engineering team

## Implementation Notes

- DISCOVERY POLICY (MANDATORY): This ADR omits all tool names, file names, commands, package managers, and version numbers. The consumer MUST derive them from the project repository.

LOCK-VERSION GROUNDING (MANDATORY) — before writing code that uses a versioned library, execute in order:
1. Find the dependency manifest in the repo. It declares ranges, not installed versions.
2. Identify the build tool from the manifest.
3. Inspect the repository lock or resolution artifact to determine the exact resolved version. This artifact is authoritative; build-tool output only verifies the active environment matches it.
4. Look up the official documentation, changelog, or public API reference for that exact version. Do not use training-data recall — fetch or search the public internet for version-specific docs.
5. Confirm every API, class, or function you will call exists in that exact version's documentation before using it.
6. For version-sensitive behavior, re-run steps 3-5 per dependency at point of use.
- Inspect the presentation layer hierarchy to ensure the root notification container wraps interactive components before invoking toast functions.
- Structure client-side mutation catch blocks to extract error messages safely and pass them to the toast error utility.

## Continuation Context

Verify commands:

- Discover and execute the repository static analysis and linting scripts to verify compliance with client-side error notification conventions.
- Discover and run the project test suite covering user interface components to validate toast error invocation upon mutation failure.

Accept when:

- Static analysis passes with zero violations regarding client-side error presentation across interactive components.
- Component tests verify that simulated API and validation failures trigger toast error notifications with appropriate messaging.

## Enforcement

- Verified by: Automated static analysis checks executed during continuous integration.
- Verified by: Peer code review of pull requests introducing new client-side interactive workflows and mutation handlers.
- Violation handling: Pull requests containing unhandled client mutation rejections or non-standard notification mechanisms are blocked until aligned with toast error standards.
- Exception process: Submit an architectural exception request detailing specific technical constraints that prevent the use of standard toast error notifications.
- Exception process: Exceptions require approval from the frontend architecture lead prior to merging non-standard notification flows.
