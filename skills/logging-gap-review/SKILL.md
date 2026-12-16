---
name: logging-gap-review
description: Check security events are logged, retained, and alerted on.
---

# logging-gap-review

## When to use

Use this skill to check security events are logged, retained, and alerted on. Work only on targets you are authorized to test.

## Steps

1. List critical actions: login, privilege change, data export.
2. Verify each produces a log with actor, time, and outcome.
3. Check retention period and tamper protection on log storage.
4. Confirm alerts fire for the events that matter.

## Evidence to record

Event-to-log matrix, retention values, and alert coverage.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
