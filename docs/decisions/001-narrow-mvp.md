# 001: Narrow the planned MVP

- **Status:** Proposed
- **Date:** 2026-12-30

## Context

The broader vision includes laboratory information, clinical nutrition, cultural adaptation, local prices, availability, behavior, and open-source infrastructure. That scope is too broad for a safe first build. The project does not yet have the professional collaboration, privacy process, or review protocol required for health information.

## Decision

The planned MVP evaluates whether existing professional nutrition guidance is feasible for a concrete household context, using traceable evidence. It does not diagnose, prescribe, or create or modify a treatment plan.

The planned MVP uses synthetic cases. Laboratory information and clinical context remain outside the planned MVP until a separate scope decision establishes professional collaboration, privacy rules, and a review protocol.

## Boundaries

- The system accepts professional guidance as input.
- It reports missing price, availability, or rule evidence as `unknown`.
- It does not infer diagnoses from symptoms or test results.
- Clinically meaningful substitutions require professional review.
- Work with real participants requires consent, privacy rules, an escalation path, and professional oversight.

## Consequences

- The first deliverables are a case schema, synthetic cases, a deterministic validator, and reproducible tests.
- At least five cases require qualified professional review before public benchmark results are published.
- The benchmark cannot establish clinical efficacy or disease prevention.

## Success condition

Proceed beyond the benchmark only if the validator shows a reproducible improvement in the accuracy of feasibility checking or in professional review burden compared with both the manual check and the direct LLM response described in the [benchmark plan](../benchmark-plan.md). If it does not, revise or stop the approach before building further.
