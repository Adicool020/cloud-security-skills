---
name: network-exposure-map
description: Map public entry points and compare them with intended exposure.
---

# network-exposure-map

## When to use

Use this skill to map public entry points and compare them with intended exposure. Work only on targets you are authorized to test.

## Steps

1. List public IPs, load balancers, and open ports from cloud config.
2. Match each exposure to a documented purpose.
3. Flag management ports and databases reachable from the internet.
4. Review security-group rules for broad source ranges.

## Evidence to record

Exposure table, purpose match, and overly broad rules.

## Safety limits

- Authorized testing only: in-scope targets, your own accounts, and your own test data.
- No denial of service, no brute force beyond what the program rules allow, and no access to other people's data.
- Stop at the smallest proof that shows impact, then record and report.
