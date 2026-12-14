# Policy Assurance: study-level coding

This folder contains the study-level Policy Assurance coding behind *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*. Category definitions and decision rules are in the [codebook](../../Codebook/README.md).

| File | Content |
|---|---|
| `README.md` | Coverage, column definitions, and notation |
| `policy_assurance.csv` | The coding table, one row per study |

## Coverage

Assurance applies only after a policy is operational, and only to an evaluation of whether a deployed intent is being met. The table lists the 39 studies that report such a function: 29 from the general intent-based networking stratum and 10 from the security-oriented stratum. Rows are sorted by paper title. Stage coverage for every corpus study is listed in [`corpus.csv`](../corpus.csv). The rules that exclude a study from this stage are in the [codebook](../../Codebook/README.md#policy-assurance).

## Columns

| Column | Content |
|---|---|
| Paper | Title, authors, venue, and year |
| Sub-Corpus | `General` or `Security` (the security-oriented stratum, marked `§` in the paper) |
| Assurance Scope | One dominant scope per study |
| Assurance Mechanism | Every mechanism the study reports, separated by semicolons |
| Resolution Routing | Every route the study reports, separated by semicolons |
| Rationale and Evidence | The basis for each decision, with verbatim quotations from the source. Lines are labelled `Scope`, `Mechanism`, `Routing`, and `Evidence`, with optional `Secondary` (a serious alternative that was not counted) and `Note` lines |

## Notation

| Value | Column | Meaning |
|---|---|---|
| Not specified | Assurance Scope | An assurance function is present, but the source does not state what it evaluates |
| Not reported | Assurance Mechanism | An assurance function is present, but no identifiable mechanism is reported (`‡` in the paper) |
| Open loop | Resolution Routing | Deviations are evaluated but not routed |
| (not specified) | Resolution Routing | The source does not state what happens after a deviation is found |
