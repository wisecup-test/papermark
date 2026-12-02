---
version: 2
name: cross-cutting-before-implementing-updating-any-cryptog-599e
description: "Crypto Module for Secure Token Generation and SHA-256 Hashing: Before Implementing Updating Any Cryptographic Services"
metadata:
  actual:
    adr_id: 599e806c-d3b3-4f3d-9dac-255bfe5465c4
    status: accepted
    candidate_group_id: cdaf203e-45f6-491c-bf86-bff76eb1faef
    evidence:
      source: deep
  scope:
    root: .
    paths:
      - app/**
      - lib/api/auth/**
      - lib/auth/**
      - lib/incoming-webhooks/**
---

# Crypto Module for Secure Token Generation and SHA-256 Hashing: Before Implementing Updating Any Cryptographic Services

Scope: applies to `app/**`, `lib/api/auth/**`, `lib/auth/**`, `lib/incoming-webhooks/**`.

These rules are ALWAYS ACTIVE for:
- All application modules generating session tokens, webhook secrets, preview tokens, and authentication identifiers.
- All service layers performing deterministic pseudonymization or hashing of user attributes and sensitive secrets.

### Rules

- **R-599E806C-001** MUST: Before implementing or updating any cryptographic services referencing dependencies, the consumer MUST inspect the repository lock or resolution artifact to determine the exact resolved runtime and dependency versions.

### Verify

- Discover and execute the project verification test suite to confirm all cryptographic token generation and hashing tests pass.
- Discover and execute the repository static analysis and security linter scripts to ensure no forbidden pseudorandom or deprecated cryptographic calls exist.

**Accept when:**

- All session token generation, webhook secret generation, and cryptographic nonce creation invoke crypto.randomBytes with at least 32 bytes of cryptographically secure entropy.
- All token digests, identity pseudonymization routines, and integrity verifications use crypto.createHash with the sha256 algorithm.
- Automated verification passes without any use of insecure pseudorandom generators or obsolete hashing algorithms across security-sensitive services.

<enforcement>
Claude Code MUST NOT skip or defer verification.
- Verified by: Static analysis rules inspecting codebases for prohibited pseudorandom invocations and unapproved hash functions.
- Verified by: Automated test suites validating token entropy size and deterministic digest behavior.
- Verified by: Peer code review by security and platform domain owners prior to production deployment.
- Violation handling: CI test suites fail and block PR merge when insecure random generators or non-approved hash algorithms are detected.
- Violation handling: Violations identified during code review require remediation to use approved cryptographic primitives prior to merge.
- Violation handling: Legacy implementations detected in security audits must be refactored following standard deprecation workflows.
- Exception process: Submit an architectural exception request detailing the mathematical necessity for an alternative cryptographic primitive or entropy source.
- Exception process: Obtain documented sign-off from the security review team prior to merging.
- Exception process: Record all accepted exceptions in the security architecture registry with explicit deprecation or rotation timelines.
</enforcement>
