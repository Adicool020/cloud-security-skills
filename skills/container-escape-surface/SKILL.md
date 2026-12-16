---
name: container-escape-surface
description: Review container privileges, mounts, and capabilities.
---

# container-escape-surface

## When to use

Use this skill to review container privileges, mounts, and capabilities. Work only on targets you are authorized to test.

## Steps

1. Check privileged mode, added capabilities, and host namespaces.
2. List mounted host paths and docker socket exposure.
3. Review image user and writable filesystem areas.
4. Verify seccomp and AppArmor profiles are applied.

## Evidence to record

Container config table and escape-relevant settings.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
