# Intent-Driven Security Policy Automation — SoK

This repository accompanies the paper *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*.

The paper maps research on four stages of intent-driven policy automation: Intent Capture, Intent Translation, Policy Enforcement, and Policy Assurance. The corpus contains 135 peer-reviewed studies published between 2020 and 2026, drawn from general intent-based networking and from security-oriented work.

## Contents

| Folder | Content |
|---|---|
| [`Search/`](Search/README.md) | Database search protocol: exact search strings, fields and filters as executed, and record counts per database |
| [`Codebook/`](Codebook/README.md) | Category definitions, stage boundaries, and decision rules used to code every study |
| [`Coding/`](Coding/README.md) | The corpus list and the study-level coding tables for the four stages |

## Reading order

1. Read the [codebook](Codebook/README.md) for what each category means and where each stage begins and ends.
2. Use [`Coding/corpus.csv`](Coding/corpus.csv) to see which stages each study covers.
3. Open the stage folders under [`Coding/`](Coding/README.md) for the coding of each study, with the rationale and verbatim evidence behind every decision.

All tables are UTF-8 CSV files that GitHub displays as tables.
