---
name: s3-bucket-audit
description: Review bucket policies, ACLs, and public-access blocks.
---

# s3-bucket-audit

## When to use

Use this skill to review bucket policies, ACLs, and public-access blocks. Work only on targets you are authorized to test.

## Steps

1. List buckets and their public-access settings.
2. Check bucket policies for public principals and conditions.
3. Verify encryption, versioning, and access logging.
4. Test anonymous read/list only where rules allow and stop at proof.

## Evidence to record

Bucket table, policy summary, and anonymous-access result.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
