---
name: serverless-permissions
description: Review function roles, triggers, and environment secrets.
---

# serverless-permissions

## When to use

Use this skill to review function roles, triggers, and environment secrets. Work only on targets you are authorized to test.

## Steps

1. List functions, triggers, and execution roles.
2. Flag wildcard permissions in function policies.
3. Check environment variables for plain-text secrets.
4. Verify unauthenticated triggers are intentional and rate-limited.

## Evidence to record

Function table, role summary, and trigger exposure notes.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
