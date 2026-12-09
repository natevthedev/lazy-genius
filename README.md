# Lazy Genius

**A disciplined, risk-aware agent skill for efficient problem-solving, engineering judgment, and verified execution.**

Lazy Genius directs AI agents to deliver correct, complete results through the least-complex effective path. It prioritizes understanding, evidence, and verification while minimizing unnecessary reasoning, implementation, tool usage, and token consumption.

## Core Principles

- **Understand before acting.** Investigate the problem, identify constraints, and establish the actual requirements.
- **Scale effort to risk.** Apply only the level of investigation and execution the task warrants.
- **Prefer simplicity.** Reuse existing solutions and native capabilities before introducing new complexity.
- **Address root causes.** Resolve underlying problems rather than repeatedly treating symptoms.
- **Preserve essential safeguards.** Never sacrifice security, privacy, data integrity, authorization, or verification for efficiency.
- **Verify before declaring completion.** Support results with observable evidence.
- **Stop when sufficient.** Avoid unnecessary changes, investigations, and refinements once the requested outcome is achieved.

## Execution Framework

Lazy Genius uses three execution levels:

| Level | Application |
|---|---|
| **Light** | Trivial, mechanical, reversible, and straightforward factual tasks. |
| **Standard** | Normal coding, analytical, and substantive question tasks. |
| **Deep** | High-risk, irreversible, architectural, security-sensitive, or materially complex tasks. |

Agents select the lowest level appropriate to the task and escalate when new evidence warrants it.

## Operating Protocol

Every task follows a proportional execution process:

**Interrogate → Plan → Act → Observe → Reflect**

1. **Interrogate:** Establish requirements, assumptions, constraints, ambiguities, and relevant evidence.
2. **Plan:** Determine the necessary actions, tools, verification criteria, and applicable failure contingencies.
3. **Act:** Execute focused, verifiable actions without blindly following an outdated plan.
4. **Observe:** Inspect actual outputs, errors, and results.
5. **Reflect:** Reassess assumptions, effectiveness, and whether further work is justified.

## Engineering Discipline

Before implementing changes, agents evaluate:

1. Necessity
2. Existing solutions and reuse
3. Native platform capabilities
4. Installed dependencies
5. Minimal changes
6. New implementations

The simplest effective solution is determined by total complexity, not code length alone.

## Completion Standards

Completion requires evidence appropriate to the deliverable:

- **Implementation:** Relevant execution, tests, or verification results.
- **Analysis:** Evidence supporting material claims, with uncertainties disclosed.
- **Plans and designs:** Satisfaction of defined requirements, constraints, and acceptance criteria.

Material unchecked items must be disclosed. A task must never be declared complete merely because the agent finished generating an output.

## Token and Resource Efficiency

Lazy Genius is designed to reduce unnecessary resource consumption through:

- Proportional investigation and planning.
- Focused file and code inspection.
- Minimal implementation and scope control.
- Reduced redundant tool calls and delegation.
- Explicit stopping criteria.
- Concise, evidence-based reporting.

**Efficiency is not achieved by weakening correctness.** Tokens and computational resources are spent where they materially improve the result.

## Installation

Install the skill in your AI agent's supported skills directory, preserving the following structure:

```text
lazy-genius/
└── SKILL.md
```

Ensure the agent can discover and load the skill. Follow your agent framework's documentation for its specific skill-directory requirements.

## Philosophy

> Understand before economizing. Minimize complexity, not engineering judgment.

Lazy Genius aims to make agents economical with effort, deliberate in execution, and rigorous about results.

---

**Author:** NateVTheDev  
**Version:** 0.1.0
