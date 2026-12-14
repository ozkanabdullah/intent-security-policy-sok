# Policy Assurance: study-level coding

This folder contains the study-level Policy Assurance coding behind *Proactive, Robust Security at Scale: A Systematization of Intent-Driven Security Policy Automation*. Category definitions and decision rules are in the [codebook](../../Codebook/README.md).

| File | Content |
|---|---|
| `README.md` | Coverage, column definitions, and notation |
| `policy_assurance.csv` | The coding table, one row per study |

## Coverage

Assurance applies only after a policy is operational, and only to an evaluation of whether a deployed intent is being met. The table lists the 39 studies that report such a function: 29 from the general intent-based networking stratum and 10 from the security-oriented stratum. Rows are sorted by paper title.

The 33 studies below were screened for this stage and are omitted because they report no assurance function:

**The system detects attacks or anomalies, IDS-style, and responds with a new defense policy; it does not track a deployed intent** (10)

- *A Formal Model of Security Controls' Capabilities and Its Applications to Policy Refinement and Incident Management* (Basile et al., IEEE/ACM ToN 2026)
- *An Intelligent Intent-Aware System for DDoS Attacks Detection and Mitigation in IoT Networks* (Saiyed, Al-Anbagi & Hossain, IEEE IoT-J 2026)
- *An Intent-Driven Network Security Policy Generation Method* (Liu, Chang, Zhang & Meng, ICCC 2024)
- *BASTION: Beyond automated service and security orchestration for next-generation networks* (Bernabé Murcia, Zarca & Skármeta, Computer Networks 2025)
- *Dynamic Security Provisioning for Cloud-Native Networks: An Intent-Based Approach* (Settanni, Zamponi & Basile, IEEE CSR 2024)
- *Intent-Based Networking With Deep Reinforcement Learning for Detecting Decreased Rank Attacks in Low-Power and Lossy IoT Networks* (Haqdad et al., IEEE IoT-J 2026)
- *Intent-based Network Slice Reconfiguration for Elastic Battlefield Communication* (Castañares & Tosh, IEEE MILCOM 2024)
- *Neuro-Symbolic Intent-Based Intrusion Detection System for Internet of Medical Things* (Sun et al., IEEE IoT-J 2026)
- *PACE: Policy Adaptation for Cybersecurity Events Through Formal Verification of LLM-Generated Firewall Policies* (Samdaliri & Yao, IEEE BigData 2025)
- *Unifying the Fragmented Perimeter: A Hybrid Mesh Firewall Architecture for Zero-Trust Enforcement in Heterogeneous Networks* (Thamizhiniyan & Maranco, ICADCS 2026)

**The intent goal is embedded in a reward or optimization objective, and no separate conformance finding is produced** (10)

- *Agentic Orchestration for Security Requirement Translation in Next-Generation Private Networks: A Lyapunov-Constrained Multi-Agent Reinforcement Learning Approach* (Yu et al., ACM AIAAS 2026)
- *GraphSSC: An Adaptive Virtual Network Function Orchestration Framework in Zero-Trust Cloud-Edge IoT Networks* (Wang et al., IEEE IoT-J 2026)
- *Intent-Based Autonomous Network Framework Guided by Large Language Model* (Guo et al., IEEE Trans. Automation Science and Engineering 2025)
- *Intent-Based Networking With QoS-Aware Routing in SDN Using AHP-Based AI Prioritization and Optimization* (Ali et al., IEEE IoT Journal 2026)
- *Intent-Based Radio Scheduler for RAN Slicing: Learning to Deal With Different Network Scenarios* (Nahum et al., IEEE Trans. Mobile Computing 2026)
- *Intent-driven orchestration of serverless applications in the computing continuum* (Filinis et al., Future Generation Computer Systems 2024)
- *Multi-LLM Cooperation-Based Joint Intent-Driven Network Slicing and Resource Allocation* (Han et al., IEEE Wireless Communications Letters 2026)
- *Network Intent Decomposition and Optimization for Energy-Aware Radio Access Network* (Wang et al., IEEE TVT 2026)
- *Privacy-Preserving Intelligent Intent-Based Network Slicing for IoT Systems* (Haj Hussein & Ibnkahla, IEEE IoT Journal 2025)
- *R-IBN: A reinforcement learning-based intent-driven framework for end-to-end service orchestration and optimization* (Asif, Khan & Song, Computer Networks 2025)

**Runtime evaluation is not tied to a deployed intent (generic fault recovery, incident troubleshooting, xApp conflict handling, key renewal)** (4)

- *AI-Native O-RAN Architectures for 6G: Toward Real-Time Adaptation, Conflict Resolution, and Efficient Resource Management* (Salmi et al., IEEE TNSM 2026)
- *Applying Digital Twins to Optical Networks with Cloud-Native SDN Controllers* (Vilalta et al., IEEE Communications Magazine 2023)
- *Intent-Driven Network Management with Multi-Agent LLMs: The Confucius Framework* (Wang et al., ACM SIGCOMM 2025)
- *Scalable AI-driven intent-based vehicle-to-everything communications for secure, low-latency, and energy-efficient smart cities* (Ahmad, Ali & Ali, Vehicular Communications 2025)

**Checks are performed only before activation, or on the intended policy set rather than the deployed state** (3)

- *Future Factories With 6G: Agentic AI and Cyber-Physical Digital Twins* (Li et al., IEEE IoT-J 2026)
- *Intent-Driven MVNO Architecture for Cross-Border 5G/6G Networks in Africa: Toward the One Africa Digital Economy* (Rallabandi, Cherladine, Mahadasu & Gudla, IEEE CTUS-EMEA 2025)
- *Intent-Driven Security Policy Management for Software-Defined Systems* (INTPOL; Chowdhary, Sabur, Vadnere & Huang, IEEE TNSM 2022)

**Metrics or feedback are presented to the operator or user, who alone judges conformance** (2)

- *LLNet: An Intent-Driven Approach to Instructing Softwarized Network Devices Using a Small Language Model* (Angi, Sacco & Marchetto, IEEE TNSM 2025)
- *VNF Placement Problem: A Multi-Tenant Intent-Based Networking Approach* (Leivadeas & Falkner, ICIN 2021)

**The post-deployment check is an evaluation performed by the authors, not a system component** (2)

- *Intent-LLM: A Framework for Automated Network Configuration Through Code Generation* (Provvedi, Seidenari, Picano & Fantacci, IEEE TCCN 2026)
- *Practical Implementation of Intent-Based Networking Using OpenDaylight and Rasa* (Abouelseoud & El-Aasser, ICMISI 2025)

**Intents are inferred from deployed configuration without comparison to a target** (2)

- *A deterministic approach for extracting network security intents* (Ribeiro et al., Computer Networks 2022)
- *Mind the Semantic Gap: Policy Intent Inference from Network Metadata* (Mercian et al., IEEE NetSoft 2021)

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
