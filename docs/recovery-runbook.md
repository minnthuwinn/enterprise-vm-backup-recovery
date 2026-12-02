# Illustrative backup and recovery runbook

**Reusable checklist — not a transcript of completed production checks.**

Define the required recovery point objective (RPO), recovery time objective (RTO), service ownership and approval process before using this framework.

## Backup readiness

- Review recent backup job results, available recovery points, chain health and repository capacity.
- Confirm retention requirements, access controls and software licensing and support requirements.
- Consider protected, independent backup copies and periodic restore exercises according to organizational requirements.
- Record failures and assign corrective actions. A successful backup job is not proof of recoverability.

## Recovery procedure

1. Confirm scope, impact and authority to perform recovery. Preserve relevant incident evidence according to policy.
2. Select a recovery point based on the incident timeline, integrity requirements and available backups.
3. Restore to an isolated recovery environment where practical; avoid IP or identity conflicts with production systems.
4. Validate VM boot, disks, services and network configuration. For a security-related incident, coordinate integrity checks and remediation with the responsible security and application owners before reconnecting.
5. If the candidate is unsuitable, evaluate an earlier recovery point.
6. Recover application data with the application owner as required, checking version compatibility and data consistency.
7. Obtain appropriate authorization before returning the workload to production. Verify service behavior and monitor recovery.
8. Record the actual recovered data point, elapsed recovery time, validation results, residual risks and follow-up ownership.

## Blank evidence record

| Field | Entry |
| --- | --- |
| Incident reference | Internal reference |
| Required RPO / RTO | Service-owner approved targets |
| Selected recovery point | Actual recorded value |
| Restore start / completion | Actual recorded timestamps |
| VM and application checks | Observed results |
| Data consistency checks | Application-owner validation |
| Approval and follow-up | Internal record |

RPO is the acceptable data loss expressed as time; RTO is the target time to restore service. Neither is demonstrated merely by a successful VM boot or a backup schedule.

This framework is general guidance and does not imply that all recommended controls or validation steps were implemented in the author's production environment.
