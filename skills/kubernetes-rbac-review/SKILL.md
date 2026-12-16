---
name: kubernetes-rbac-review
description: Review cluster roles, bindings, and service-account power.
---

# kubernetes-rbac-review

## When to use

Use this skill to review cluster roles, bindings, and service-account power. Work only on targets you are authorized to test.

## Steps

1. List cluster-admin bindings and who holds them.
2. Check service accounts with secret-read or pod-exec rights.
3. Review namespace isolation and network policies.
4. Verify audit logging captures sensitive API calls.

## Evidence to record

Binding table, powerful service accounts, and logging status.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
