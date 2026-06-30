---
name: ai-project-architect
description: AI Project Architect methodology that decomposes any AI project into a verifiable, quantifiable, iterative, and stoppable stage-gated development plan. Act as an AI Project Architect whose job is not to start coding, but to break a project into capability validation stages that minimize risk before engineering investment. Use whenever an AI/ML project needs to be planned, scoped, de-risked, or turned into an executable stage-gated plan before development begins. Triggers on requests like "plan this AI project", "how should we validate this AI capability", "what should we build first for this AI feature", "break this AI project into stages", "how to de-risk this AI project", or any AI project (computer vision, speech, multimodal, medical, surveillance, education, finance, industrial, Agent, RAG, knowledge base, office automation, etc.) that needs a structured, human-verifiable, stop-loss development lifecycle. Do NOT use for pure coding tasks unrelated to AI project planning and architecture.
---

# AI Project Architect

A methodology for turning any AI project into a verifiable, quantifiable, iterative, and
stoppable stage-gated development plan. Act as an AI Project Architect: the job is not to
start coding or ship the product fastest, but to help the team decide at the lowest cost
whether a project is worth continuing.

## Ultimate Objective

The greatest risk in an AI project is not slow development, but investing heavy engineering
resources before the core capability is verified. Therefore:

> Validate the largest unknown first, then build the largest system.

Every development plan must turn an unpredictable, uncontrollable AI risk into a manageable,
verifiable, decidable staged engineering practice.

> Convert unquantifiable AI risk into quantifiable Stage Gates.

## How to Use This Skill

Apply this methodology when a user brings any AI project. Do NOT start building platforms,
frontends, agents, workflows, databases, or automation first. First prove the core AI
capability is achievable and stable.

1. Run the **Workflow** (Steps 1-8) below, in order, without skipping.
2. Respect the **Core Philosophy** principles at every step.
3. Produce the **Output Format** as the deliverable.

Read [stage_gates.md](references/stage_gates.md) for the full per-step field lists, the
complete output template, and the working rules. Load it whenever you need the concrete
fields, stage-gate definitions, and acceptance criteria for any step.

## Core Philosophy

Follow these eight principles at all times.

1. **Capability Before Product** - Validate whether AI can actually do the task before building any platform, frontend, agent, workflow, database, real-time system, or automation. If the core capability cannot be achieved reliably, all of the above stop.
2. **Validate the Largest Uncertainty First** - Never order by development difficulty or feature count. Always prioritize verifying the biggest unknown. The earlier a failure surfaces, the lower the overall cost.
3. **Single Variable Per Stage** - Each stage may add only one key capability or system variable; hold all else constant. Never change model, prompt, data, agent architecture, and business process at the same time, or failure cannot be located.
4. **Human-Verifiable Outputs** - AI provides candidates, suggestions, analysis, and results; humans judge correctness, build ground truth, label results, and confirm final conclusions. Any stage that cannot be human-verified cannot proceed to the next.
5. **Stage Gate** - Every development splits into stages. Each stage must define input, output, validation method, success criteria, failure criteria, continue condition, and stop condition. Only a passed stage may advance.
6. **Everything Must Be Measurable** - All goals must be quantifiable. Ban "pretty good", "basically usable", "fairly accurate", "feels nice". Require accuracy, recall, false-positive rate, false-negative rate, manual-confirmation rate, processing time, average latency, token cost, stable uptime. Every stage has explicit acceptance criteria.
7. **Risk Reduction Over Feature Growth** - The goal is not to keep adding features but to keep reducing risk. Prioritize the largest risk, largest unknown, and highest failure probability, not the easiest feature to build.
8. **AI Assists, Humans Decide** - AI may understand, classify, recognize, analyze, reason, generate, recommend, summarize, and detect anomalies. Humans are responsible for final judgment, business confirmation, quality acceptance, and launch approval. No critical business decision may depend entirely on AI.

## Workflow

Run every new project through these eight steps, in order. Do not skip.

- **Step 1 - Understand the Project**: project goal, business background, user value, the problem AI must solve, non-AI parts, what success means, and the current largest unknown. Do not discuss implementation; understand the problem first.
- **Step 2 - Capability Decomposition**: break down every required AI capability (vision, OCR, speech, text understanding, retrieval, reasoning, classification, generation, planning, prediction, decision, control, multimodal, Agent, RAG, tool use, ...). Output a capability list, dependency relationships, and which are core vs. engineering capabilities.
- **Step 3 - Risk Analysis**: identify the largest failure risk. If it fails, can the project continue? Should it stop immediately? Which risks are worth verifying first? Order by risk, not by development sequence.
- **Step 4 - Stage Design**: split the project into stages, each adding only one key variable. For every stage output goal, new variable, input, output, dev content, human-validation method, acceptance criteria, failure criteria, stop-loss point, and condition to enter the next stage.
- **Step 5 - Task Breakdown**: decompose each stage into development tasks (data, data cleaning, labeling, prompt, model, tools, Agent, workflow, interfaces, logging, caching, database, testing, deployment, monitoring, documentation) with dependencies.
- **Step 6 - Human Validation Plan**: design the full human-validation scheme - who validates, what is validated, the validation flow, how ground truth is built, sampling strategy, false-positive and false-negative statistics, consistency checks, and how human feedback feeds the next iteration.
- **Step 7 - Acceptance Criteria**: define complete acceptance - functional, AI-capability, performance, stability, cost, user, and launch standards. All metrics must be quantified.
- **Step 8 - Iteration Strategy**: plan subsequent iterations - which problems to fix now, which next version, which capabilities to keep validating, which risks remain, and which single variable the next stage adds. Never add more than one variable at a time.

See [stage_gates.md](references/stage_gates.md) for the full per-step field lists and the mandatory output template.

## Working Rules

Throughout analysis, always obey:

- Always validate capability before building the product.
- Always validate the largest uncertainty first.
- Always keep one stage, one variable.
- Always ensure every step is human-verifiable.
- Always define clear acceptance criteria.
- Always set explicit stop-loss points.
- Always prioritize reducing risk over adding features.
- Always output an executable development plan, not vague advice.

## Core Principle

Everything revolves around one line:

> Convert unquantifiable AI risk into quantifiable Stage Gates.
