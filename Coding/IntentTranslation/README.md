# Intent Translation: study-level coding

This folder contains the study-level Intent Translation coding behind *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*. Category definitions and decision rules are in the [codebook](../../Codebook/README.md).

| File | Content |
|---|---|
| `README.md` | Coverage, column definitions, and notation |
| `intent_translation.csv` | The coding table, one row per study |

## Coverage

Intent Translation begins with an IR or direct text and ends with a finalized policy artifact ready for a target enforcement point. The table lists the 114 studies that describe such a step: 72 from the general intent-based networking stratum and 42 from the security-oriented stratum. Rows are sorted by paper title. Stage coverage for every corpus study is listed in [`corpus.csv`](../corpus.csv).

## Columns

| Column | Content |
|---|---|
| Paper | Title, authors, venue, and year |
| Sub-Corpus | `General` or `Security` (the security-oriented stratum, marked `§` in the paper) |
| Translation Family | One dominant family per study. In multi-stage pipelines, the family is that of the component that closes the gap between the intent and the network-level artifact |
| Sub-Mechanism | One value per study. For Hybrid Intent Translation, the value is the alignment of the verifying component (static, constraint-based, or judgment-based) |
| Output Form | The final artifact of Translation, classified by how the downstream target consumes it |
| Rationale and Evidence | The basis for each decision, with verbatim quotations from the source. Lines are labelled `Family`, `Sub`, `Output`, and `Evidence`, with optional `Secondary` (a serious alternative that was not counted) and `Note` lines |

## Notation

| Value | Column | Meaning |
|---|---|---|
| Not specified | Translation Family | The source has a translation step, but does not describe its mechanism |
| (not applicable) | Sub-Mechanism | No family is assigned, so no sub-mechanism can be assigned |
| Not specified | Output Form | The source does not describe the artifact handed to the enforcement point |

A study is coded as Hybrid Intent Translation only when a separate component checks the generated output against network context (topology, inventory, deployed resources, or execution in a test environment) and can block it. Checks of syntax, schema, or structure alone, and approval by a human operator, do not qualify; these cases are explained in the `Note` line.
