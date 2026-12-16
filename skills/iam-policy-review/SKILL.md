---
name: iam-policy-review
description: Read IAM policies for wildcard actions, resources, and privilege paths.
---

# iam-policy-review

## When to use

Use this skill to read IAM policies for wildcard actions, resources, and privilege paths. Work only on targets you are authorized to test.

## Steps

1. List policies attached to users, roles, and groups in scope.
2. Flag wildcard actions on sensitive services.
3. Trace assume-role chains to higher privilege.
4. Check permission boundaries and session policies actually apply.

## Evidence to record

Policy table, wildcard findings, and privilege-path diagram.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
