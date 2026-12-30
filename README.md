# Health Equity

Health Equity is an open-source research project about the gap between professional health guidance and the conditions a person has to follow it.

## Why

Many people understand what a health professional recommends but lack the money, time, food access, support, or continuity to follow it. When a plan is not followed, Health Equity looks for the barrier instead of assuming a lack of discipline.

Well-being should not be a privilege.

## Current scope

The planned MVP is a reproducible benchmark and deterministic validator for checking whether existing, professionally reviewed nutrition guidance fits a household context.

The project focuses on:

- budget, food availability, time, equipment, and household size;
- traceable sources, dates, assumptions, and missing evidence;
- explicit results instead of confident guesses;
- synthetic cases before any work with real people's health data.

The system does not create diagnoses, prescriptions, treatment changes, or independent clinical recommendations. Clinically specific outputs require professional review.

## Not in scope yet

- interpreting symptoms or laboratory results;
- changing medication or treatment;
- a public nutrition chatbot, meal-tracking app, or marketplace;
- research with real participants.

## Status

Pre-MVP. The planned MVP's next deliverables are a reviewed case schema, synthetic benchmark cases, a deterministic validator, and reproducible tests.

## Documentation

- [Safety boundaries](docs/safety-boundaries.md)
- [Benchmark plan](docs/benchmark-plan.md)
- [Initial architecture](docs/architecture.md)
- [Glossary](docs/glossary.md)
- [MVP decision record](docs/decisions/001-narrow-mvp.md)
- [Research note](docs/research/zavala-2016-ensanut-barriers.md)
- [Contributors](CONTRIBUTORS.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Do not add personal health data, private participant information, or unlicensed datasets.

## License

Licensed under the [Apache License 2.0](LICENSE).
