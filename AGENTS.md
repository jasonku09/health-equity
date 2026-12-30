# AGENTS.md

Health Equity is a research tool: a benchmark and a deterministic validator that check whether existing professional nutrition guidance fits a household context. The repository currently contains documentation only. The tech stack and folder layout are not decided yet.

## Read before working

- `docs/glossary.md` before any task. Use its terms exactly.
- `docs/safety-boundaries.md` before producing outputs, data, or examples.
- `docs/decisions/001-narrow-mvp.md` and `docs/architecture.md` before proposing scope or design.

## Domain rules

- Treat professional guidance as fixed input. When a required constraint has sufficient evidence and is not met, report `violates`; when required evidence is missing, report `unknown` and name what is missing; leave the guidance unchanged.
- Keep validator logic deterministic. An LLM may help extract or explain, never decide.
- Give every price and availability claim a source and a date.
- Use only synthetic cases, clearly labeled as fictional. Never add health data about real people.

## Decisions are made by the team

Scope, safety, data policy, tech stack, folder layout, and architecture are decided by the team in `docs/decisions/`. When a task depends on one of these and no decision exists, stop and tell the human which decision is needed. Draft a decision record only when a human asks for one.

## Writing documentation

- Describe each decision and alternative by what it is, in plain words.
- Write for a reader who has seen no earlier conversation. Everything a reader needs is in the repository.
- When a new term is needed, add it to `docs/glossary.md` in the same change.
- Use PascalCase names such as `ClinicalConstraint` for objects or types. Use lowercase glossary terms such as "clinical constraint" for their definitions.

## Stop and ask a human when

- a task needs clinical judgment;
- a task involves data about real people;
- a change would alter the planned MVP's scope;
- the glossary or the decisions do not settle a question.
