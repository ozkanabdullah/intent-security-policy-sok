# Coding

This folder contains the study-level coding behind *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*. Each stage of the pipeline has its own folder with a coding table and a README. Category definitions and decision rules for all stages are in the [codebook](../Codebook/README.md).

| File or folder | Content |
|---|---|
| [`corpus.csv`](corpus.csv) | Every corpus study, with its BibTeX key and the stage tables that include it |
| [`IntentCapture/`](IntentCapture/README.md) | How a human-expressed goal enters the system: capture family, sub-mechanism, and intermediate representation (IR) |
| [`IntentTranslation/`](IntentTranslation/README.md) | How the captured intent becomes a finalized policy artifact: translation family, sub-mechanism, and output form |
| [`PolicyEnforcement/`](PolicyEnforcement/README.md) | How the artifact is applied to its target: granularity, deployment strategy, control structure, and operational integrity |
| [`PolicyAssurance/`](PolicyAssurance/README.md) | How the operational policy is checked against the intent: scope, mechanism, and resolution routing |

## Corpus and stage coverage

The corpus contains 135 studies. A study appears in a stage table only if it defines a mechanism for that stage, so each stage has its own denominator.

| Stage | Studies coded |
|---|---|
| Intent Capture | 111 |
| Intent Translation | 114 |
| Policy Enforcement | 83 |
| Policy Assurance | 39 |

In `corpus.csv`, a ✓ in a stage column means the study is included in that stage's table. An empty cell means the study defines no mechanism for that stage. The reasons a study falls outside a stage follow from the stage boundaries and exclusion rules in the codebook.

## Using the files

- All tables are UTF-8 CSV files, one row per study, sorted by paper title.
- The `Paper` column (title, authors, venue, and year) is identical across all files and can be used to join them.
- The codebook cites example studies by BibTeX key. `corpus.csv` resolves each key to its paper.
