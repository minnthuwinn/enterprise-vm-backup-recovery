# IP-004 — Enterprise VM Backup & Service Recovery

**Project type:** Anonymized production infrastructure engineering case study

## Overview

I installed and configured Veeam Backup & Replication on Windows Server and integrated it with a production VMware vSphere environment. My work covered VM backup configuration, operational handover and hands-on VM recovery.

This case study also describes a recovery-point selection decision made during a production service disruption. It focuses on my infrastructure responsibilities, not application administration or security forensics.

## Engineering contributions

- Deployed the backup application and integrated it with VMware infrastructure.
- Configured full and incremental VM backups with daily, weekly and monthly schedules.
- Delegated routine backup management to a junior engineer after implementation.
- Performed production VM restorations on multiple occasions.
- Evaluated alternative recovery points during a service disruption, restored an earlier VM backup and recovered application data from a developer-managed database backup.

## Logical backup architecture

```mermaid
flowchart LR
    V["VMware vSphere workloads"] --> B["Veeam Backup & Replication"]
    B --> R["VM recovery points"]
    R --> T["Restored VM"]
    D["Separate application data backup"] --> T
    T --> S["Service functionality checks"]
```

The diagram illustrates logical backup and recovery relationships, not physical storage placement or a complete disaster recovery architecture.

## Recovery decision

During a production incident, the newest VM recovery point was unsuitable based on post-restore observations. I rejected that point, restored an earlier VM backup and restored application data separately. Service functionality was recovered according to my operational account.

A successful restore is not proof of complete application integrity or achievement of an agreed recovery objective.

## Documentation

- [Backup implementation and operations](docs/backup-operations.md)
- [Recovery-point selection case study](docs/recovery-case.md)
- [Illustrative backup and recovery runbook](docs/recovery-runbook.md)

## Related infrastructure experience

- [IP-002 — Enterprise VMware virtualization and data center infrastructure](https://github.com/minnthuwinn/enterprise-vmware-datacenter-infrastructure)
- [IP-003 — NGINX origin isolation after NFS storage failure](https://github.com/minnthuwinn/nginx-nfs-failure-isolation-case-study)

## Evidence and confidentiality

This portfolio documents first-hand experience as reported by its author. It does not include customer identifiers, operational logs, deployment-specific security details, exact retention settings or backup repository configuration. No vendor support status, licensing status, measured recovery time, zero data loss, compliance certification or independently audited results are asserted.

The runbook is illustrative operational guidance, not a record of checks performed. No separate reproducible lab is claimed.
