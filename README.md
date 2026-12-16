# Agent-Sandbox

**Purpose:** A small, reproducible, human-supervised workspace for evaluating AI assistant behavior.

The project begins with practical tests of factual discipline, uncertainty calibration, correction behavior, instruction-following, and cross-session continuity. It is designed to produce inspectable evidence, not marketing claims.

## Principles

- Separate observed behavior from explanations about internal mechanisms.
- Distinguish facts, inferences, hypotheses, and unknowns.
- Preserve exact prompts, outputs, model identifiers, settings, timestamps, and scoring rationales where disclosure is permitted.
- Compare systems under matched conditions.
- Record failures and ambiguous results, not only successes.
- Do not infer consciousness, sentience, intentions, or subjective experience from conversational performance.
- Protect private information. Never commit API keys, tokens, passwords, private conversation data, or identifying information without explicit authorization.
- Check provider terms and data-handling requirements before submitting sensitive material to any service.

## First research track

**AI reasoning and reliability:** Can a model identify uncertainty, resist unsupported premises, correct its own errors, and preserve relevant context across sessions?

See:
- [Research plan](docs/RESEARCH_PLAN.md)
- [Evaluation protocol](docs/EVALUATION_PROTOCOL.md)
- [Scoring rubric](docs/SCORING_RUBRIC.md)
- [Initial test set](tests/INITIAL_TEST_SET.md)
- [Protocol deviation record](docs/PROTOCOL_DEVIATIONS.md)
- [Experiment log template](templates/EXPERIMENT_LOG_TEMPLATE.md)

## Scope and limitations

This repository initially supports manual, phone-friendly evaluations. It does not yet contain an automated benchmark runner, validated psychometric instrument, representative model sample, or peer-reviewed findings. Scores are structured observations, not definitive measurements of general intelligence.

## Contributing

Use the experiment log template. Keep test prompts stable when comparing systems. Label any modified prompt as a new version. Explain scoring decisions and preserve contradictory evidence.

## Status

**Initial framework established. One protocol deviation is documented; no valid experiment results or performance findings are claimed yet.**
