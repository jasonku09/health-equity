# Benchmark plan

## Goal

Measure whether Health Equity improves the accuracy of feasibility checking and reduces professional review burden for existing professional guidance.

## Comparison

Each case has expected results that serve as the reference. Three approaches are scored against them:

1. a manual check, in which a person reviews the case by hand, with time and errors recorded;
2. a direct LLM response, with the model, version, prompt, and date recorded;
3. Health Equity's validator and audit report.

Any additional system must have documented selection criteria and terms that permit comparison.

## Cases

Create 30–50 fictional, clearly labeled cases varying one or more of:

- budget and location;
- food availability and source coverage;
- household size;
- preparation time and equipment;
- clinical constraints;
- preferences and cultural context;
- missing or uncertain information.

The expected results of at least five cases must receive in-depth review by a qualified nutrition professional before public benchmark results are published.

## Metrics

- correct handling of clinical constraints;
- false `complies` and false `violates` results;
- appropriate `unknown` results when evidence is missing;
- cost, availability, time, and equipment fit;
- substitution acceptability;
- professional review time and correction rate;
- reproducibility from a clean installation.

These metrics evaluate feasibility and auditability. They do not establish disease prevention or clinical efficacy.
