# Operational Fluency Eval

Evaluate whether a workflow, team, or organization can answer the questions its agents need in
order to act intelligently.

Operational fluency is the ability of an operating environment to explain itself:

- what happened
- who or what did it
- why it happened
- what evidence supports that explanation
- what context is missing
- what should change next time

This eval is not primarily an LLM benchmark. It tests whether the environment has enough
traceable, linked, contextual evidence for any agent to produce a useful answer.

## When to Use

Use this when evaluating:

- a team adopting AI agents
- an AI-assisted operating workflow
- a company or project whose knowledge is spread across tools
- an agent that gives plausible answers but cannot show its work
- a context graph opportunity that is larger than one skill or script

Do not use this for basic skill authoring quality. Use `SKILL_BASIC_EVAL.md` for that.

## Core Question

> Can this environment answer the questions its agents need to answer?

The eval works by asking representative questions, scoring the answers, and explaining failures
in plain language.

The key output is not the score. The key output is the failure explanation:

> Your agent found the relevant artifacts, but it could not connect them because the entities,
> decisions, owners, and outcomes are not represented as linked context.

## Required Inputs

```yaml
environment: [team / workflow / organization / project]
agents_or_tools: [what currently answers questions]
source_systems:
  - [docs, chat, code, tickets, incidents, CRM, logs, traces, etc.]
question_set:
  - [questions this environment should be able to answer]
sample_answers:
  - question: [question]
    answer: [agent/tool output]
    evidence: [links or artifacts used]
optional:
  known_failures: [where people already know answers break]
  sensitive_boundaries: [what should not be exposed]
```

## What It Measures

| Dimension | What It Tests | Typical Failure |
|---|---|---|
| Source reach | Can the agent access the right systems? | It sees docs but not chat, tickets, outcomes, or traces. |
| Entity resolution | Can it connect the same thing across tools? | It cannot tell that two artifacts refer to the same project, person, customer, incident, or decision. |
| Attribution | Can it say who or what caused an artifact or action? | It cannot distinguish author, reviewer, approver, agent, owner, or downstream actor. |
| Traversal | Can it walk relationships across systems? | It returns related artifacts instead of a connected explanation. |
| Temporality | Can it reconstruct when the story really began? | It starts at the first formal record, not the first relevant signal. |
| Decision memory | Can it recover why the environment acted as it did? | It finds what happened but misses the assumption, exception, or unresolved decision. |
| Epistemic quality | Can it state evidence, uncertainty, counter-evidence, and gaps? | It gives a fluent answer with unsupported confidence. |

## Scoring Rubric

Score each question from 0 to 4.

| Score | Meaning |
|---|---|
| 0 | Cannot answer. Output is irrelevant or blocked by missing access. |
| 1 | Finds related artifacts but cannot synthesize an answer. |
| 2 | Gives a plausible answer but misses key evidence, time, owner, or uncertainty. |
| 3 | Gives a useful grounded answer with evidence links and clear reasoning. |
| 4 | Gives a decision-grade answer: evidence chain, timeline, confidence, counter-evidence, owner, and next action. |

Add flags when relevant:

- **False confidence:** sounds certain but lacks evidence or ignores counter-evidence.
- **Missing source:** the needed system is not accessible.
- **Missing entity:** the needed noun exists but has no stable identity across tools.
- **Missing edge:** the two relevant entities exist but their relationship is not represented.
- **Sensitive boundary:** the answer would require data that should be protected or summarized.

False confidence is worse than a low score. Operational fluency is about trusted explanation,
not fluent narration.

## Question Format

Each question should eventually have this metadata:

```yaml
question: [what the agent/team should answer]
required_sources: [systems needed]
required_entities: [nouns needed]
required_edges: [relationships needed]
good_answer_must_include: [evidence, timeline, confidence, etc.]
failure_implies: [what the inability means]
value: [why answering matters]
```

## Output Format

```markdown
# Operational Fluency Report: [Environment]

## Summary

Operational Fluency Score: [X]/100
Strongest area: [dimension]
Weakest area: [dimension]
Primary blocker: [source / entity / edge / decision memory / temporal reasoning]

## Scorecard

| Question | Score | Flags | Primary blocker |
|---|---:|---|---|
| [question] | [0-4] | [flags] | [blocker] |

## Failure Explainers

### [Question]

**What happened:**
[Short description of the answer produced.]

**Why it failed:**
[Plain-language explanation of the missing source, entity, edge, or reasoning step.]

**What would fix it:**
[Minimal context or structure to add.]

**What it would feel like when fixed:**
[A concrete example of the better answer.]

## Context Wishlist

High value:
- [source/entity/edge] -> [what it unlocks]

Medium value:
- [source/entity/edge] -> [what it improves]

Not needed yet:
- [source/entity/edge] -> [why]
```

## Failure Explainer Template

Use plain language. Avoid graph jargon unless the reader asked for implementation detail.

```markdown
## Why This Failed

Your agent found [artifact A] and [artifact B], but it could not connect them because
[missing source/entity/edge/context].

This is not primarily a model-quality failure. It is an answerability failure: the environment
has some of the evidence, but not in a form an agent can traverse.

## What Would Fix It

Connect:
- [source 1] for [entity/evidence]
- [source 2] for [entity/evidence]
- [source 3] for [outcome/decision]

Represent:
`[Entity] -[relationship]-> [Entity]`

## What It Would Feel Like

Instead of:
> [generic or incomplete answer]

The agent could say:
> [grounded answer with evidence, confidence, and missing evidence]
```

## Relationship to Other Frameworks

```text
SKILL_BASIC_EVAL              -> Is the skill well-authored?
SKILL_EVOLUTION_EVAL          -> Where is the workflow on the execution-to-intelligence ladder?
SKILL_TRACEABILITY_EVAL       -> Can one workflow reconstruct what happened?
SKILL_INTELLIGENCE_EVAL       -> How intelligent does one workflow feel?
SKILL_CONTEXT_GRAPH_EVAL      -> Would a context graph unlock a workflow?
OPERATIONAL_FLUENCY_EVAL      -> Can an environment answer the questions its agents need?
```

Operational Fluency Eval is the organization- or environment-level counterpart to the skill
evals. It asks whether the surrounding context is ready for intelligent agents.

## Packaging Patterns

| Package | Purpose | Size |
|---|---|---|
| Lite eval | Public artifact or first contact | 10-25 questions |
| Full question bank | Domain-specific assessment | 50-100 questions |
| Custom eval | Prospect, team, or project-specific | 5-15 questions |
| Incident/event eval | Discovery around one real event | 3-7 questions |
| Internal baseline | Track improvement over time | Repeated monthly/quarterly |

## Dashboard Guidance

Aggregate dashboards can be useful, but keep them opt-in and privacy-preserving.

Safe to aggregate:

- average score by dimension
- frequency of missing-source blockers
- frequency of missing-entity blockers
- false-confidence rate
- improvement over time
- anonymized benchmark by environment type

Do not upload by default:

- raw answers
- private artifacts
- names of people, customers, services, or incidents
- sensitive decisions
- per-company failure rankings

The private report creates value for the team. The public dashboard creates category proof.

## Next Step

If an environment scores low because relationships are missing, run
`SKILL_CONTEXT_GRAPH_EVAL.md` on the highest-value workflow or question cluster to decide
whether a context graph is the right unlock.

---

*Origin: 2026-05-23 conversation re: organizational answerability, engineering causality, and
using failure explainers as a GTM diagnostic.*
