# cloud-security-skills

Cloud security skills: IAM, storage, CI secrets, containers, and exposure mapping. Authorized testing only.

## Skills

- [iam-policy-review](skills/iam-policy-review/SKILL.md): Read IAM policies for wildcard actions, resources, and privilege paths.
- [s3-bucket-audit](skills/s3-bucket-audit/SKILL.md): Review bucket policies, ACLs, and public-access blocks.
- [metadata-ssrf](skills/metadata-ssrf/SKILL.md): Check applications cannot reach cloud metadata endpoints.
- [secrets-in-ci](skills/secrets-in-ci/SKILL.md): Audit CI pipelines for leaked, printed, or over-shared secrets.
- [container-escape-surface](skills/container-escape-surface/SKILL.md): Review container privileges, mounts, and capabilities.
- [kubernetes-rbac-review](skills/kubernetes-rbac-review/SKILL.md): Review cluster roles, bindings, and service-account power.
- [serverless-permissions](skills/serverless-permissions/SKILL.md): Review function roles, triggers, and environment secrets.
- [logging-gap-review](skills/logging-gap-review/SKILL.md): Check security events are logged, retained, and alerted on.
- [network-exposure-map](skills/network-exposure-map/SKILL.md): Map public entry points and compare them with intended exposure.
- [backup-restore-check](skills/backup-restore-check/SKILL.md): Verify backups exist, are encrypted, and actually restore.

## License

MIT. See [LICENSE](LICENSE).
