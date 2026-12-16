---
name: metadata-ssrf
description: Check applications cannot reach cloud metadata endpoints.
---

# metadata-ssrf

## When to use

Use this skill to check applications cannot reach cloud metadata endpoints. Work only on targets you are authorized to test.

## Steps

1. Find server-side fetch features and test metadata addresses.
2. Verify IMDSv2 or equivalent token requirements are enforced.
3. Check egress rules from app subnets to metadata IPs.
4. Review container task roles for over-broad credentials.

## Evidence to record

Fetch points tested, metadata response behavior, and egress rules.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
