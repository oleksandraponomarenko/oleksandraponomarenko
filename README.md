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
| 05 | [ARIG Lab File Sorting](https://github.com/oleksandraponomarenko/arig-lab-file-sorting) | Ongoing | [Workflow overview](#05--arig-lab-file-sorting) |

```mermaid
flowchart LR
    O["Oleksandra Ponomarenko"] --> R["AI research"]
    O --> E["Agent engineering"]
    O --> H["Human–AI collaboration"]
    O --> A["Analytics and field studies"]
    R --> L["01 · ARIG Lab"]
    E --> L
    E --> W["Workflow design, governance and cross-review"]
    H --> D["02 · The Digital Amanuensis"]
    H --> B["03 · Budget Workflow"]
    A --> M["04 · The Maltese Index"]
    E --> S["05 · ARIG Lab File Sorting"]
    H --> S
    classDef owner fill:#15394a,color:#ffffff,stroke:#15394a
    classDef direction fill:#177973,color:#ffffff,stroke:#103b42
    classDef project fill:#f4c36d,color:#103b42,stroke:#b58031
    classDef method fill:#e4e7dd,color:#103b42,stroke:#8fa9a0
    class O owner
    class R,E,H,A direction
    class L,D,B,M,S project
    class W method
```

## 01 · ARIG Lab

Can I correct one behaviour without changing how an assistant responds to unrelated requests? In my independent research programme, I test how agents follow instructions, retrieve information and adapt to a user.

By 24 December 2026, the lab had a working cloud prototype and controlled pilots. The [public research summary](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase#counting-notes) covers 17 prototype investigations, 10 model variants and 349 passing software tests across two macOS suites. In the adapter pilot, no condition passed more than 4 of 16 held-out cases. The results did not support a deployment recommendation.

<details>
<summary>Research map and project status</summary>

```mermaid
flowchart LR
    L["ARIG Lab"] --> B["Agent behaviour"]
    L --> M["Memory and retrieval"]
    L --> A["Contextual adaptation"]
    B --> R["R1 · Synthetic Agent Lab"]
    B --> S["R2 · Authorization Boundaries"]
    B --> T["R3 · Cross-Agent Propagation"]
    M --> H["Memory Atlas · In progress"]
    M --> I["04 · Maltese Index · Completed"]
    A --> G["Grey Crow · Private"]
    classDef root fill:#15394a,color:#fff,stroke:#15394a
    classDef area fill:#177973,color:#fff,stroke:#103b42
    classDef study fill:#e4e7dd,color:#103b42,stroke:#8fa9a0
    class L root
    class B,M,A area
    class R,S,T,H,G study
    style I fill:#f4c36d,color:#103b42,stroke:#b58031
```

The R1–R3 simulators and [Memory Atlas](#memory-atlas) remain private. [The Maltese Index](https://github.com/oleksandraponomarenko/the-maltese-index) is a completed public study.

</details>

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

## 05 · ARIG Lab File Sorting

Which files can an agent move safely, and which ones need my review? I designed a workflow for an initial archive migration and for new files arriving in a single inbox.

I define the [sorting rules](https://github.com/oleksandraponomarenko/arig-lab-file-sorting/blob/main/SORTING_RULES.md) and decide ambiguous cases. The agent records each proposed move, its destination and the reason for it. The [Excel audit log](https://github.com/oleksandraponomarenko/arig-lab-file-sorting/blob/main/File-Sorting-Log.xlsx) uses synthetic examples to show how to check each decision without exposing personal documents.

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

All research and projects presented here are undertaken in a personal capacity and do not represent my employer.
