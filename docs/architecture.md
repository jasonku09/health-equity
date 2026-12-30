# Initial architecture

The planned MVP is a traceable feasibility layer around existing professional guidance. It does not create clinical guidance.

```text
Existing professional guidance
            |
            v
  Structured guidance and constraints
            |
            v
  Household context
            |
            v
  Deterministic feasibility checks
            |
            v
        Audit report
```

## Core objects

- `Guidance`: a recommendation received from a qualified professional.
- `ClinicalConstraint`: a requirement from professional guidance that the system must preserve and cannot change.
- `HouseholdConstraint`: a practical limit such as budget, availability, time, or equipment.
- `HouseholdPreference`: a negotiable choice such as taste, culture, or schedule.
- `FoodItem`: an item with source, date, region, price, unit, and uncertainty.
- `EvaluationCase`: a synthetic scenario with inputs and expected results.
- `AuditReport`: results, evidence, assumptions, and unresolved unknowns.

## Design rules

1. Structured facts are preferred over free-text confidence.
2. Every price and availability claim has a source and date.
3. Missing evidence is represented as `unknown`.
4. Deterministic checks protect clinical constraints.
5. An LLM, if used, may help extract or explain; it is not the clinical authority.
6. Outputs are reproducible from versioned inputs.

Laboratory support and clinical-record processing are outside the planned MVP. They require a separate scope decision, professional collaboration, privacy rules, and safety tests.
