---
name: secrets-in-ci
description: Audit CI pipelines for leaked, printed, or over-shared secrets.
---

# secrets-in-ci

## When to use

Use this skill to audit CI pipelines for leaked, printed, or over-shared secrets. Work only on targets you are authorized to test.

## Steps

1. List workflows, triggers, and secret scopes.
2. Check pull-request triggers from forks cannot reach secrets.
3. Look for secrets echoed in logs or artifacts.
4. Verify short-lived OIDC credentials replace long-lived keys.

## Evidence to record

Workflow table, secret scope notes, and log/artifact findings.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
