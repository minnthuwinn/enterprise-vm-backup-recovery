# Production recovery-point selection

## Scope

A production application running in a customer-managed VM experienced a service disruption. The infrastructure engineer was responsible for VM-level containment, backup restoration and network access controls. Operating-system and application administration were owned by the customer; database backup creation was handled by developers.

## Recovery sequence

```mermaid
flowchart TD
    A["Service disruption"] --> B["Contain affected workload"]
    B --> C["Restore candidate VM recovery point"]
    C --> D{"Candidate suitable?"}
    D -->|No| E["Reject unsuitable recovery point"]
    E --> F["Restore earlier VM recovery point"]
    D -->|Yes| G["Application data recovery as needed"]
    F --> G
    G --> H["Verify service functionality"]
```

1. Contained the affected workload at the virtualization layer.
2. Restored the newest available candidate backup into a separate VM for evaluation.
3. Identified indicators that made the candidate unsuitable for service recovery and rejected it.
4. Selected and restored an earlier VM recovery point.
5. Restored application data using a separately maintained database backup.
6. Recovered service functionality and introduced firewall-controlled network access.

## Reported result

The application returned to operation according to the engineer's account. The recovery illustrates why a recent backup is not necessarily the appropriate recovery point, and why independently maintained application data backups can complement VM backups.

No exact incident dates, attack details, access rules, client identifiers or current deployment-specific weaknesses are disclosed. The account does not establish a clean forensic state, eradication of a threat, data completeness, measured RPO/RTO or zero data loss. Formal security closure and application-level integrity are separate responsibilities.

## Evidence status

The implementation and service recovery are author-reported. Raw backup job histories, forensic findings and recovery validation records are not included. The diagram is a generalized decision flow rather than a timestamped incident record.
