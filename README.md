# Oleksandra Ponomarenko

**Multi-agent workflows · LLM evaluation · Research design · Clinical analytics**  
Kyiv, Ukraine

I design workflows for AI agents from different providers. My first test of a handover is simple. **Can a new agent reconstruct the task, identify the decisions already made, and tell me what still needs verification without reading the original conversation?**

I work on that question in [Local LLM Lab](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase), an independent research project. I direct two agents, define the acceptance criteria, and decide when the evidence supports closing a task. I lead the design, development, evaluation, and governance of multi-agent research workflows, using AI coding agents for implementation, independent review, and verification.

## ARIG Lab research programme

I study how agents act on instructions, how they retrieve relevant information, and how they adapt to the person they work with. This map tracks the projects as they develop.

```mermaid
flowchart TD
    A["ARIG Lab · Research Programme"]
    A --> B["Agent Behaviour"]
    A --> C["Memory & Retrieval"]
    A --> D["Contextual Adaptation"]
    B --> E["R1 · Synthetic Agent Lab"]
    B --> F["R2 · Authorization Boundaries"]
    B --> G["R3 · Cross-Agent Propagation"]
    C --> H["Atlas · In progress"]
    C --> I["Maltese Index · In progress"]
    D --> J["Grey Crow · Private repository"]
```

The three simulators (R1–R3) and [Memory Atlas](#memory-atlas) are in private repositories. [The Maltese Index](https://github.com/oleksandraponomarenko/the-maltese-index) is public and ongoing.

## How the lab works

| Design decision | What it changes |
| --- | --- |
| [Keep project state in Git](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-004.md) | Each task records its owner, status, dependencies, completion criteria, evidence, and next action. A handover tells the incoming agent which part it owns and when to bring a decision back to me. |
| [Keep the first research passes independent](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-002.md) | Two agents work from the same brief, then cross-review their findings. I ask them to trace disagreements back to the sources before I accept a conclusion. |
| [Define when a check runs](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/methodology/quality.md#a-check-with-a-defined-trigger) | I made a read-only journal check part of every journal commit and the end-of-session review. An agent implemented the checker in Python. I review whether the work meets the task’s acceptance criteria. |

One early [roadmap review](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-001.md) exposed a problem. The plan described the work ahead but left out both the starting state and the target. I sent it back for a rebuild and commissioned an independent review before approving the revised plan.

## Local LLM research

I want to find out how a local system can adapt to one person’s language, reasoning, and working habits, and how much of that adaptation survives a change of model.

The lab has an approved roadmap and documented requirements. The local deployment and adaptation experiments are in the planning stage.

- **[Adaptation evaluation](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/evidence/adaptation-evaluation-plan.md)** — Compare baseline and adapted configurations on the same tasks using the same criteria. Repeat the comparison after replacing the underlying model.
- **[Regression diagnosis](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/blob/HEAD/cases/case-003.md)** — Give the owner control over updates. Record versions and configuration, compare a suspect state with a known-good baseline, rerun a small set of behavioral checks, and support rollback where feasible.

### Memory Atlas

Memory Atlas is part of my broader research into personalized local AI systems.

I am investigating how an individual's accumulated interaction history can inform the design of persistent, portable, and user-controlled contextual memory.

The research explores three related questions:

- What information should persist across sessions?
- How can a user inspect, correct, and control that information?
- How can contextual continuity be preserved when the underlying model changes?

This work informs the memory and adaptation architecture planned for Local LLM Lab.

## Models, tools & methods

- **Conversational models and assistants** — OpenAI GPT models via ChatGPT, Anthropic Claude, Google Gemini, xAI Grok, and Microsoft Copilot.
- **Coding agents** — OpenAI Codex and Claude Code for repository tasks, implementation, documentation, and independent review.
- **Project memory and tooling** — Git, GitHub, branch-based development, pull requests, Markdown, CSV, Visual Studio Code, and Python-based research and validation utilities.
- **Behavioral evaluation** — scope and authorization boundaries, handling of uncertainty, transfer of corrections across contexts, and the human effort required to recover from errors.
- **Clinical data and reporting** — CTMS, EDC, Excel, SharePoint, and Microsoft 365 for cross-system analysis, monthly KPI reporting, and quality review.

### The Digital Amanuensis — Human–AI Collaboration in Practice

I conducted a retrospective study of my collaboration with AI assistants during the development of a literary manuscript, spanning May–November 2026.

| Selected conversations | Messages | Active days | Text tokens |
|:---:|:---:|:---:|:---:|
| 15 | 3,495 | 44 | 2.03M |

The study examines delegation, dictation, narrative continuity, research assistance, editorial decisions, and manuscript version management.

A document-level comparison confirmed that eleven separate sections accounted for all 3,180 nonempty body paragraphs of one assembled draft, in sequence and without gaps.

The research also examines how an author maintains creative control while working intensively with generative AI.

*Retrospective case study. Manuscript in progress. Private source material.*

## Field studies

### [Organizing and Searching ChatGPT Archives — The Maltese Index](https://github.com/oleksandraponomarenko/the-maltese-index)

How do you find one small dog across 134 conversation threads? I tested a local workflow that combines image recognition with clues from nearby messages. In a second search, I reviewed 276 images and found 18 additional photographs of Emily that the dog detector had missed.

### [Agent Workflow Field Notes](https://github.com/oleksandraponomarenko/agent-workflow-field-notes)

I document what happens when an agent receives a real assignment. A one-time file reorganization and a recurring inbox workflow raise a deceptively tricky question. Which permissions carry over to the next run?

### [Budget Workflow](https://github.com/oleksandraponomarenko/budget-workflow)

I designed a recurring workflow for planning, reconciling, and reviewing a budget with AI assistance. The case study shows how I set the rules, reviewed the agent’s analysis, and made the decisions.

[Open the Excel demo workbook](https://github.com/oleksandraponomarenko/budget-workflow/blob/main/Beyond-the-Spreadsheet.xlsx) with six months of synthetic data.

### [The Seminalis Incident — A Single-Jacket Field Study](https://github.com/oleksandraponomarenko/the-seminalis-incident)

One jacket. Six months of persistent perfume. A surprisingly good reason to define a stopping rule.

After partial treatment, rinsing, and airing, I found the scent acceptable and stopped the study. The observation answered my practical question. It could tell me neither how much fragrance remained nor which step made the difference.

*Study completed in November 2026. Sample size: one jacket.*

## Scientific & professional background

I trained in histology at Taras Shevchenko National University of Kyiv (Master of Natural Sciences) and have 17+ years of experience in clinical research. My work has included international audits and oversight of two sites that passed FDA inspections.

As a Project Lead / Project Analyst at ICON plc, I consolidate data across clinical systems, prepare monthly KPI reports for project managers and oversight directors, and review monitoring reports for quality. I also serve as my department’s subject matter expert for AI adoption and gave two internal presentations in 2026.

My experience in clinical research shapes how I approach AI systems. I bring the same attention to traceability, evidence quality, protocol adherence, exception handling, and the distinction between a reported outcome and a verified result.

I apply these principles to human–agent collaboration, particularly when agents operate across tools, sessions, and organizational boundaries.

[Competencies and supporting evidence](https://github.com/oleksandraponomarenko/ARIG-Lab-showcase/tree/HEAD/competencies) 

Additional materials available upon request.

© 2026 Oleksandra Ponomarenko. All rights reserved.
