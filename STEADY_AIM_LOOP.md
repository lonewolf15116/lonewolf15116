# Steady Aim Loop (SAL V4)

**Flagship research and engineering philosophy of Mahesh Reddy Pagadala**

Version 4.0 · 25 December 2026

> Hold the goal steady; let evidence change the route.

The Steady Aim Loop is an evidence-led decision framework for pursuing consequential research and engineering objectives under uncertainty. It favours mastering a validated mechanism through deliberate practice, precise execution and repeatable verification over proliferating untested approaches.

## Principles

- **Steady purpose, flexible methods.** Separate the objective from the current approach.
- **Correctness before optimality.** Establish that a mechanism works within its stated scope before optimising it.
- **Reliability before expansion.** Demonstrate repeatability and understand failure boundaries before scaling.
- **Precision before frequency.** Prioritise informative actions and repeatable execution over activity volume.
- **Evidence before adaptation.** Change strategy when evidence warrants it, not merely because change is possible.
- **Compounding capability.** Preserve reusable knowledge, tooling, and lessons from both successes and failures.
- **Integrity throughout.** State uncertainty, respect ethical and operational constraints, and never confuse process completion with scientific discovery.

## The ten stages

| Stage | Responsibility | Required outcome |
| --- | --- | --- |
| 1. Aim | Define the real objective and distinguish it from the preferred method. | Explicit objective and measurable success criteria. |
| 2. Protect | Identify risks to time, resources, safety and credibility; preserve an exit route. | Risk budget and stopping conditions. |
| 3. Prepare | Separate verified facts, assumptions and unknowns; gather decision-relevant evidence. | Evidence inventory and unresolved questions. |
| 4. Diagnose | Identify mechanisms, bottlenecks, competing explanations and falsifiers. | Testable diagnosis and strong alternatives. |
| 5. Challenge | Distinguish binding constraints from conventions and untested assumptions. Preserve the objective and safeguards. | Record which constraints must hold and what evidence would justify changing the others. |
| 6. Reframe | Redesign the approach if it does not answer the real question. | Justified problem formulation; no retrospective moving of goalposts. |
| 7. Orchestrate | Work backwards from the goal, sequence dependencies, allocate resources and anticipate second-order effects. | Coherent, high-leverage execution plan with contingencies. |
| 8. Test | Run the smallest informative, reversible experiment with appropriate controls and predefined criteria. | Reproducible evidence, including negative results. |
| 9. Decide | Compare evidence against the criteria; continue, revise, abstain or stop. | Recorded decision, rationale and scope. |
| 10. Compound | Convert validated findings and failures into reusable infrastructure, knowledge and capabilities. | Durable artifacts and lessons for the next cycle. |

```mermaid
flowchart TD
    A[Aim] --> B[Protect]
    B --> C[Prepare]
    C --> D[Diagnose]
    D --> X[Challenge]
    X --> E[Reframe]
    E --> F[Orchestrate]
    F --> G[Test]
    G --> H[Decide]
    H --> I[Compound]
    I --> A
```

Stopping a particular approach is a valid outcome. The next cycle may pursue a different method or objective when warranted.

## Research and engineering gates

1. **Novelty and feasibility:** For research, investigate prior art and define a differentiated question before committing significant resources. For engineering, establish the problem, constraints and acceptance criteria.
2. **Correctness:** Test against strong simple baselines and suitable controls; document tested scope, failure modes and residual uncertainty.
3. **Reliability:** Evaluate reproducibility, independent or held-out evidence where appropriate, and sensitivity to assumptions.
4. **Optimality:** Investigate efficiency or performance improvements only after the relevant correctness requirements are satisfied.
5. **Adaptation and scale:** Expand or adapt only when evidence supports the change and its risks are understood.

Limit concurrent independent research investigations to two; routine engineering work may use a proportionate version of the loop. A new investigation should explicitly identify what will be paused if capacity is exhausted.

## Decision record

For consequential decisions, record:

- Objective and success criteria.
- Known facts, assumptions, unknowns and risk limits.
- Constraints questioned, evidence for each and safeguards retained.
- Alternatives, falsifiers and chosen execution sequence.
- Experiment, controls, predefined decision criteria and observed evidence.
- Disposition: continue, revise, abstain or stop.
- Scope, remaining uncertainty and what evidence would change the decision.
- Reusable artifacts and lessons.

## Application

SAL V4 is domain-independent. In machine learning it may govern runtime correctness, reproducible evaluation or adaptive computation; in quantitative modelling it may govern statistical validity, uncertainty and regime-dependent reliability. It does not prescribe any single algorithm or guarantee successful outcomes.

This document describes an adopted personal methodology and synthesis of established research, engineering and decision-making practices. It does not claim that the individual methods are novel scientific inventions or that the framework itself has been independently validated.

**Steady in purpose. Flexible in method. Precise in execution. Relentless in verification. Compounding in capability.**
