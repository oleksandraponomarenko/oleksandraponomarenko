# Oleksandra Ponomarenko

**AI Agent Engineering · Human–AI Collaboration · LLM Evaluation · Research Design · Analytics**

Kyiv, Ukraine

I design and direct workflows for AI agents across model families. My first test of a handover is simple. **Can a new agent reconstruct the task, identify the decisions already made and tell me what still needs verification without reading the original conversation?**

I define the research questions, set acceptance criteria and decide when the evidence supports closing a task. I use agents for implementation, independent review and verification.

## Explore the portfolio

| No. | Project | Status | Explore |
|:---:|---|---|---|
| 01 | [ARIG Lab](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase) | Active research | [Prototype and pilot results](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/main/evidence/2026-12-24-lab-progress.md) |
| 02 | [The Digital Amanuensis](https://github.com/oleksandraponomarenko/the-digital-amanuensis) | Completed study | [Live dashboard](https://oleksandraponomarenko.github.io/the-digital-amanuensis/dashboard/) · [PDF](https://github.com/oleksandraponomarenko/the-digital-amanuensis/blob/main/assets/brief-v2.pdf) |
| 03 | [Budget Workflow](https://github.com/oleksandraponomarenko/budget-workflow) | Ongoing | [Live field guide](https://oleksandraponomarenko.github.io/budget-workflow/Field-guide.html) · [Excel workbook](https://github.com/oleksandraponomarenko/budget-workflow/blob/main/Beyond-the-Spreadsheet.xlsx) |
| 04 | [The Maltese Index](https://github.com/oleksandraponomarenko/the-maltese-index) | Completed | [Emily in Frame](https://github.com/oleksandraponomarenko/the-maltese-index/blob/main/assets/emily-in-frame.png) |
| 05 | [The Seminalis Incident](https://github.com/oleksandraponomarenko/the-seminalis-incident) | Completed | [Field study](https://github.com/oleksandraponomarenko/the-seminalis-incident#readme) |

```mermaid
flowchart LR
    O["Repository Map"] --> R["AI Research"]
    O --> E["Agent Engineering"]
    O --> H["Human–AI Collaboration"]
    O --> A["Analytics and Field Studies"]
    R --> L["01 · ARIG Lab"]
    L --> R1["R1 · Synthetic Agent Lab"]
    L --> R2["R2 · Authorization Boundaries"]
    L --> R3["R3 · Cross-Agent Propagation"]
    L --> AT["Memory Atlas · In progress"]
    L --> MI["04 · The Maltese Index · Completed"]
    L --> GC["Grey Crow · Private"]
    E --> L
    E --> W["Governance and cross-review"]
    H --> D["02 · The Digital Amanuensis"]
    H --> B["03 · Budget Workflow"]
    A --> S["05 · The Seminalis Incident"]
    classDef owner fill:#15394a,color:#ffffff,stroke:#15394a
    classDef direction fill:#177973,color:#ffffff,stroke:#103b42
    classDef project fill:#f4c36d,color:#103b42,stroke:#b58031
    classDef method fill:#e4e7dd,color:#103b42,stroke:#8fa9a0
    class O owner
    class R,E,H,A direction
    class L,D,B,MI,S project
    class W,R1,R2,R3,AT,GC method
```

## 01 · ARIG Lab

| [17 prototype investigations](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase#counting-notes) | [10 model variants](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase#counting-notes) | [349 software tests passed](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase#counting-notes) |
|:---:|:---:|:---:|
| [800 arithmetic evaluations](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/main/evidence/2026-12-24-lab-progress.md#how-much-of-a-jump-depends-on-the-metric) | [7 retrieval methods](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/main/evidence/2026-12-24-lab-progress.md#what-did-memory-add) | [128 scored dialogues](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/main/evidence/2026-12-24-lab-progress.md#did-the-adapter-earn-a-deployment-recommendation) |

Can I correct one behaviour without changing how an assistant responds to unrelated requests? In my independent research programme, I test how agents follow instructions, retrieve information and adapt to a user.

By 24 December 2026, the lab had a working cloud prototype and controlled pilots. In the adapter pilot, no condition passed more than 4 of 16 held-out cases. The results did not support a deployment recommendation.

The R1–R3 simulators and [Memory Atlas](#memory-atlas) remain private. [The Maltese Index](https://github.com/oleksandraponomarenko/the-maltese-index) is a completed public study.

### How the lab works

| Design decision | What it changes |
| --- | --- |
| [Keep project state in Git](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-004.md) | Each task records its owner, status, dependencies, completion criteria, evidence, and next action. A handover tells the incoming agent which part it owns and when to bring a decision back to me. |
| [Keep the first research passes independent](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-002.md) | Two agents work from the same brief, then cross-review their findings. I ask them to trace disagreements back to the sources before I accept a conclusion. |
| [Define when a check runs](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/methodology/quality.md#a-check-with-a-defined-trigger) | I made a read-only journal check part of every journal commit and the end-of-session review. An agent implemented the checker in Python. I review whether the work meets the task’s acceptance criteria. |

One early [roadmap review](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-001.md) exposed a problem. The plan described the work ahead but left out both the starting state and the target. I sent it back for a rebuild and commissioned an independent review before approving the revised plan.

### Local LLM research

I want to find out how a local system can adapt to one person’s language, reasoning, and working habits, and how much of that adaptation survives a change of model.

Local deployment and adaptation to my own work remain open research questions.

- **[Adaptation evaluation](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/evidence/adaptation-evaluation-plan.md)** — Compare baseline and adapted configurations on the same tasks using the same criteria. Repeat the comparison after replacing the underlying model.
- **[Regression diagnosis](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-003.md)** — Give the owner control over updates. Record versions and configuration, compare a suspect state with a known-good baseline, rerun a small set of behavioral checks, and support rollback where feasible.

### Memory Atlas

Memory Atlas is part of my broader research into personalized local AI systems.

I am investigating how an individual's accumulated interaction history can inform the design of persistent, portable, and user-controlled contextual memory.

The research explores three related questions:

- What information should persist across sessions?
- How can a user inspect, correct, and control that information?
- How can contextual continuity be preserved when the underlying model changes?

This work informs the memory and adaptation architecture under development at ARIG Lab.

## 02 · The Digital Amanuensis

An old passage slipped back into a revised chapter. How could I verify which version a reader would open? I studied the distinction between approving an edit and checking the delivered file in [a completed retrospective](https://github.com/oleksandraponomarenko/the-digital-amanuensis) on my novel in progress.

I used ordinary chat to direct research, trace character details and review proposed revisions. The [interactive dashboard](https://oleksandraponomarenko.github.io/the-digital-amanuensis/dashboard/) covers 15 conversations, 3,495 messages, 44 active days and 2.03 million visible text tokens from May to November 2026.

Joining 11 section files reproduced all 3,180 nonempty body paragraphs of Draft 5. The [evidence notes](https://github.com/oleksandraponomarenko/the-digital-amanuensis/blob/main/docs/evidence-v2.md) explain what this check established and where the delivery trail ends. The manuscript and conversations remain private.

## 03 · Budget Workflow

One payment at a pet shop covered two dogs in different households. Which expenses belong to each? I designed an ongoing budgeting workflow in which the assistant reconciles records and I make every purchase and payment.

The [live field guide](https://oleksandraponomarenko.github.io/budget-workflow/Field-guide.html) illustrates the decisions. The [repository](https://github.com/oleksandraponomarenko/budget-workflow) includes 12 scenarios and a reusable workbook with six months of synthetic data.

## 04 · The Maltese Index

How do you find one small dog across 134 conversation threads? I combined image recognition with nearby text in [a completed archive study](https://github.com/oleksandraponomarenko/the-maltese-index). In a second search, I reviewed 276 distinct images. Of 29 newly identified photographs of Emily, the dog detector missed 18.

[Emily in Frame](https://github.com/oleksandraponomarenko/the-maltese-index/blob/main/assets/emily-in-frame.png) shows the first search. [The follow-up](https://github.com/oleksandraponomarenko/the-maltese-index#what-the-second-search-found) explains why I looked beyond the detector’s shortlist.

## 05 · The Seminalis Incident

[One jacket.](https://github.com/oleksandraponomarenko/the-seminalis-incident) Six months of persistent perfume. A surprisingly good reason to define a stopping rule.

After partial treatment, rinsing, and airing, I found the scent acceptable and stopped the study. The observation answered my practical question. It could tell me neither how much fragrance remained nor which step made the difference.

*Study completed in November 2026. Sample size: one jacket.*

## Models, tools & methods

- **Conversational models and assistants** — OpenAI GPT models via ChatGPT, Anthropic Claude, Google Gemini, xAI Grok, and Microsoft Copilot.
- **Coding agents** — OpenAI Codex and Claude Code for repository tasks, implementation, documentation, and independent review.
- **Project memory and tooling** — Git, GitHub, branch-based development, pull requests, Markdown, CSV, Visual Studio Code, and Python-based research and validation utilities.
- **Behavioral evaluation** — scope and authorization boundaries, handling of uncertainty, transfer of corrections across contexts, and the human effort required to recover from errors.
- **Clinical data and reporting** — CTMS, EDC, Excel, SharePoint, and Microsoft 365 for cross-system analysis, monthly KPI reporting, and quality review.

## Scientific & professional background

I trained in histology at Taras Shevchenko National University of Kyiv (Master of Natural Sciences) and have 17+ years of experience in clinical research. My work has included international audits and oversight of two sites that passed FDA inspections.

As a Project Lead / Project Analyst at ICON plc, I consolidate data across clinical systems, prepare monthly KPI reports for project managers and oversight directors, and review monitoring reports for quality. I also serve as my department’s subject matter expert for AI adoption and gave two internal presentations in 2026.

My experience in clinical research shapes how I approach AI systems. I bring the same attention to traceability, evidence quality, protocol adherence, exception handling, and the distinction between a reported outcome and a verified result.

I apply these principles to human–agent collaboration, particularly when agents operate across tools, sessions, and organizational boundaries.

[Competencies and supporting evidence](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/tree/HEAD/competencies)

Additional materials available upon request.

© 2026 Oleksandra Ponomarenko. All rights reserved.
