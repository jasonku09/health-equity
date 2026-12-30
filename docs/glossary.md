# Glossary

## Guidance and constraints

- **Qualified professional:** a professional authorized to provide or review the relevant guidance in the applicable jurisdiction.
- **Professional guidance:** a recommendation provided by a qualified professional. It is an input to the planned MVP; the system does not create it.
- **Approved guidance:** guidance explicitly reviewed and accepted by a qualified professional for the relevant case.
- **Clinical constraint:** a requirement from professional guidance that must not be changed by the system.
- **Household constraint:** a practical limit such as budget, availability, time, equipment, or household size.
- **Household preference:** a negotiable choice such as taste, culture, or schedule. It does not make a plan infeasible by itself.
- **Household context:** everything about a household that guidance is checked against: its household constraints, including the prices and food availability where it lives, and its household preferences. Each case in the benchmark has one household context.
- **Required constraint:** a clinical or household constraint. Household preferences are not required constraints.

## Evaluation

- **MVP:** the planned benchmark and validator described in [Decision 001](decisions/001-narrow-mvp.md). It is a research tool, not an app for the public. The repository is currently in the `Pre-MVP` stage.
- **Benchmark:** synthetic cases and expected results used to evaluate the validator.
- **Validator:** deterministic code that checks guidance against a household context and produces an audit report.
- **Synthetic case:** a fictional, non-identifying scenario created for testing.
- **Rule result:** the result for one checked clinical or household constraint: `complies`, `violates`, or `unknown`.
- **Plan result:** the overall result for a household context. It is `infeasible` if any required constraint is `violates`, `unknown` if no required constraint is `violates` but at least one is `unknown`, and `feasible` only if every required constraint `complies`. Preferences are reported separately and do not determine feasibility.
- **`unknown`:** the result when required evidence or a rule is missing.
- **Needs professional review:** a flag indicating that a qualified professional must review a result before it is used.
- **Audit report:** the record of checked constraints, evidence, assumptions, results, and unresolved unknowns.
