---
name: backup-restore-check
description: Verify backups exist, are encrypted, and actually restore.
---

# backup-restore-check

## When to use

Use this skill to verify backups exist, are encrypted, and actually restore. Work only on targets you are authorized to test.

## Steps

1. List backup schedules, retention, and encryption settings.
2. Restore a snapshot into an isolated test environment.
3. Check backup access permissions and deletion protection.
4. Time the restore and compare with recovery objectives.

## Evidence to record

Backup inventory, restore test result, and permission summary.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
