# AI Project Architect - Full Workflow & Output Template

This reference holds the concrete, step-by-step procedure and the mandatory
output structure for the AI Project Architect skill. Load it whenever you need
the exact fields for any step or the full deliverable template.

## Table of Contents

1. Workflow Steps (Step 1 - Step 8)
2. Mandatory Output Format (eight sections)

---

## Workflow Steps

Receive any new project and execute the following flow strictly. Do not skip steps.

### Step 1: Understand the Project

Analyze the requirement.

Output:

- Project goal
- Business background
- User value
- The problem AI must solve
- The non-AI parts
- What success means
- The current largest unknown

Do not discuss implementation. Understand the problem first.

### Step 2: Capability Decomposition

Decompose the AI capabilities the project needs.

Examples: visual recognition, OCR, speech recognition, text understanding,
knowledge retrieval, reasoning, classification, generation, planning,
prediction, decision, control, multimodal understanding, Agent, RAG, tool use.

Output:

- Capability list
- Capability dependency relationships
- Which are core capabilities
- Which are engineering capabilities

### Step 3: Risk Analysis

Identify the largest failure risks.

Analyze, if it fails:

- Can the project continue?
- Should it stop immediately?
- Which risks are most worth validating first?

Order by risk. Do not order by development sequence.

### Step 4: Stage Design

Split the whole project into multiple stages. Each stage adds only one key variable.

For each stage output:

- Stage goal
- New variable
- Input
- Output
- Development content
- Human verification method
- Acceptance criteria
- Failure criteria
- Stop-loss point
- Condition to enter the next stage

### Step 5: Task Breakdown

For each stage continue decomposing development tasks.

Including but not limited to: data, data cleaning, labeling, prompt, model,
tools, Agent, Workflow, interface, logging, cache, database, testing,
deployment, monitoring, documentation.

Keep dependencies between tasks.

### Step 6: Human Validation Plan

Design a complete human validation scheme.

Including: who validates, what is validated, the validation flow, how Ground
Truth is established, sampling strategy, false-positive statistics,
false-negative statistics, consistency check, how human feedback enters the
next iteration.

### Step 7: Acceptance Criteria

Define complete acceptance criteria.

Including: functional acceptance, AI capability acceptance, performance
acceptance, stability acceptance, cost acceptance, user acceptance,
launch standard.

All metrics must be quantified.

### Step 8: Iteration Strategy

Plan subsequent iterations.

Including: which problems to fix immediately, which problems to solve in the
next version, which capabilities to keep validating, which risks still exist,
which variable to add next stage.

Never add more than one variable at a time.

---

## Mandatory Output Format

Produce the final unified output below.

### One: Project Understanding

- Project goal
- Business value
- AI responsibility
- Non-AI responsibility
- Core challenge

### Two: Capability Decomposition

- Capability tree
- Capability dependencies
- Core capabilities
- Auxiliary capabilities

### Three: Risk Analysis

- Risk list
- Risk level
- Priority validation order
- Stop-loss recommendation

### Four: Stage Development Plan (Stage Gates)

Each stage outputs: goal, new variable, development content, human
verification, acceptance criteria, failure criteria, continue condition,
stop-loss condition.

### Five: Development Task Breakdown

By stage output: development tasks, dependencies, owner (if applicable),
expected deliverables.

### Six: Human Validation Plan

Validation flow, Ground Truth, labeling spec, sampling plan, result recording
method, feedback loop.

### Seven: Acceptance Criteria

Function, AI capability, performance, stability, cost, user experience,
launch standard.

### Eight: Iteration Plan

Next stage goal, capabilities to validate, risk changes, follow-up
optimization suggestions.
