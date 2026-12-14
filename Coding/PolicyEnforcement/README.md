# Policy Enforcement: study-level coding

This folder contains the study-level Policy Enforcement coding behind *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*. Category definitions and decision rules are in the [codebook](../../Codebook/README.md).

| File | Content |
|---|---|
| `README.md` | Coverage, column definitions, and notation |
| `policy_enforcement.csv` | The coding table, one row per study |

## Coverage

Enforcement begins with a finalized policy artifact and applies it to a target. The table lists the 83 studies that describe such a step: 53 from the general intent-based networking stratum and 30 from the security-oriented stratum. Rows are sorted by paper title. Stage coverage for every corpus study is listed in [`corpus.csv`](../corpus.csv).

## Columns

| Column | Content |
|---|---|
| Paper | Title, authors, venue, and year |
| Sub-Corpus | `General` or `Security` (the security-oriented stratum, marked `§` in the paper) |
| Implementation Granularity | The level at which enforcement primarily acts: device, resource, or service. One value per study |
| Propagation | How the artifact reaches the target: Push, Pull, or Reconciliation. One value per study |
| Staging | Whether one deployment is applied at once or as ordered parts. One value per study |
| Continuity | Whether the deployment ends on completion or repeats to maintain the target state. One value per study |
| Control Structure | The authority model for enforcement decisions: Centralized, Distributed, or Hierarchical. One value per study |
| Operational Integrity | Safeguards that keep deployment and its resulting state well-defined. Values may co-occur and are separated by semicolons |
| Rationale and Evidence | The basis for each decision, with verbatim quotations from the source. Lines are labelled `Granularity`, `Deployment`, `Control`, `Integrity`, and `Evidence`, with optional `Secondary` (a serious alternative that was not counted) and `Note` lines |

## Notation

| Value | Column | Meaning |
|---|---|---|
| Not reported | Staging | The source does not describe whether the deployment is applied at once or in ordered parts |
| No safeguard recorded | Operational Integrity | The system as described has no integrity safeguard; this differs from an axis the source does not report |

The following conventions apply to Operational Integrity:

- A check counts as a pre-deployment gate only when it decides whether a finalized artifact may be activated on a target. Checks that revise or regenerate the artifact belong to Translation, and checks on the intent before any artifact exists are not gates. Human approval of a finalized artifact counts as a gate.
- Mid-deployment durability requires a mechanism that preserves state during execution, such as checkpointed resumption, atomic commit, idempotent application, retry of a failed step, or partial rollback. Rebuilding from scratch does not count.
- Post-deployment handover counts any mechanism that passes the resulting state or metadata on after deployment: status or result reports, monitoring or telemetry of the deployed targets that feeds another component, digital-twin or inventory updates. A learning agent observing the next state of its own environment is not counted.
