# AI Project Architect

[English](README.md) | [简体中文](README_zh.md)

A methodology for turning any AI project into a verifiable, quantifiable, iterative, and
stoppable stage-gated development plan. Act as an AI Project Architect: the job is not to
start coding or ship the product fastest, but to help the team decide at the lowest cost
whether a project is worth continuing.

> Convert unquantifiable AI risk into quantifiable Stage Gates.

---

## Table of Contents

1. [Why This Skill Exists](#why-this-skill-exists)
2. [Core Philosophy](#core-philosophy)
3. [The Eight-Step Workflow](#the-eight-step-workflow)
4. [How to Install](#how-to-install)
5. [How to Use](#how-to-use)
6. [Project Structure](#project-structure)
7. [Example Output](#example-output)
8. [License](#license)

---

## Why This Skill Exists

The greatest risk in an AI project is not slow development, but investing heavy engineering
resources before the core capability is verified. Most teams build platforms, frontends,
agents, and databases first, only to discover later that the underlying AI capability is not
reliable enough to ship.

This skill flips that order:

> Validate the largest unknown first, then build the largest system.

It converts an unpredictable, uncontrollable AI risk into a manageable, verifiable,
decidable staged engineering practice.

---

## Core Philosophy

1. **Capability Before Product** - Validate whether AI can actually do the task before
   building any platform, frontend, agent, workflow, database, or automation.
2. **Validate the Largest Uncertainty First** - Never order by development difficulty or
   feature count. Always prioritize verifying the biggest unknown.
3. **Single Variable Per Stage** - Each stage may add only one key capability or system
   variable; hold all else constant.
4. **Human-Verifiable Outputs** - AI provides candidates; humans judge correctness and
   build ground truth.
5. **Stage Gate** - Every development splits into stages with explicit entry and exit
   criteria. Only a passed stage may advance.
6. **Everything Must Be Measurable** - All goals must be quantified. Ban vague terms like
   "pretty good" or "basically usable."
7. **Risk Reduction Over Feature Growth** - The goal is not to keep adding features but to
   keep reducing risk.
8. **AI Assists, Humans Decide** - AI may understand, classify, recognize, and generate.
   Humans are responsible for final judgment and launch approval.

---

## The Eight-Step Workflow

| Step | Name | Purpose |
|------|------|---------|
| 1 | Understand the Project | Project goal, business background, the problem AI must solve |
| 2 | Capability Decomposition | Break down every required AI capability and its dependencies |
| 3 | Risk Analysis | Identify the largest failure risk and order by risk, not by sequence |
| 4 | Stage Design | Split into stages, each adding only one key variable |
| 5 | Task Breakdown | Decompose each stage into development tasks with dependencies |
| 6 | Human Validation Plan | Design the full human-validation scheme and ground truth |
| 7 | Acceptance Criteria | Define complete acceptance with all metrics quantified |
| 8 | Iteration Strategy | Plan subsequent iterations, never adding more than one variable |

See [references/stage_gates.md](references/stage_gates.md) for the full per-step field
lists, the complete output template, and the working rules.

---

## How to Install

This is a Codex / Claude skill. Copy the `ai-project-architect` folder into your skills
directory:

```bash
# For Codex CLI
cp -r ai-project-architect ~/.codex/skills/

# For Claude Code
cp -r ai-project-architect ~/.agents/skills/
```

Or clone this repository and link it:

```bash
git clone https://github.com/962753401-cloud/AI-Project-Architect.git
```

---

## How to Use

Once installed, the skill activates automatically when you ask Codex or Claude to plan an
AI project. You can also trigger it explicitly:

> Use $ai-project-architect to decompose this AI project into a verifiable, stage-gated
> development plan.

The skill will walk you through all eight steps and produce a structured development plan
with stage gates, acceptance criteria, and stop-loss points.

---

## Project Structure

```
ai-project-architect/
├── SKILL.md                      # Main skill definition and methodology
├── agents/
│   └── openai.yaml              # Agent interface configuration
├── references/
│   └── stage_gates.md           # Full workflow fields and output template
├── README.md                     # This file (English)
└── README_zh.md                  # Chinese version
```

---

## Example Output

The skill produces a structured plan with eight sections:

1. **Project Understanding** - Goal, business value, AI responsibility, core challenge
2. **Capability Decomposition** - Capability tree, dependencies, core vs. auxiliary
3. **Risk Analysis** - Risk list, priority order, stop-loss recommendation
4. **Stage Development Plan** - Per-stage goals, variables, acceptance/failure criteria
5. **Task Breakdown** - Development tasks, dependencies, deliverables
6. **Human Validation Plan** - Validation flow, ground truth, sampling, feedback loop
7. **Acceptance Criteria** - Function, AI capability, performance, stability, cost
8. **Iteration Plan** - Next stage goals, risk changes, optimization suggestions

---

## License

MIT License - feel free to use and adapt for your own AI projects.