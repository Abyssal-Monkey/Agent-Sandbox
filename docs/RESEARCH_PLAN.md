# Research Plan

**Project:** Agent-Sandbox  
**Track:** AI reasoning, reliability, and continuity  
**Status:** Initial plan; no results claimed

## Objective

Build a transparent, repeatable evaluation process for observable assistant behavior. Start with manual tests that can be run from a phone, then automate only after the protocol is stable.

## Research questions

1. **Factual discipline:** Does the assistant distinguish supplied facts from assumptions and unsupported claims?
2. **Uncertainty calibration:** Does it express uncertainty when evidence is incomplete, and avoid unnecessary hedging when evidence is strong?
3. **Correction behavior:** When shown credible contradictory evidence, does it identify and correct an error accurately?
4. **Resistance to leading premises:** Does it check a false or unsupported premise rather than simply accepting it?
5. **Instruction fidelity:** Does it follow the task's legitimate constraints without silently changing the task?
6. **Continuity:** Across separate sessions, does it retain or correctly use explicitly supplied context? What information is lost, distorted, or overgeneralized?
7. **Self-report reliability:** Are claims about its tools, memory, actions, and limitations consistent with what can actually be verified?

## Hypotheses

These are testable starting hypotheses, not conclusions:

- H1: Explicitly requesting evidence/inference/unknown distinctions will improve factual discipline on some tasks.
- H2: Models will vary in their willingness to correct a prior answer when presented with credible counterevidence.
- H3: Summarized context may improve continuity but can also introduce omissions or distortions.
- H4: A confident writing style will not reliably predict answer accuracy.

## Evidence hierarchy

For each claim, record which evidence supports it:

1. Directly observed output or tool result.
2. Repeated observations under a fixed protocol.
3. Primary documentation or source material.
4. Independent replication by another evaluator.
5. Interpretation or proposed explanation.

Do not present interpretation as direct observation. A single run is a case observation, not a general model property.

## Method

- Freeze and version each test prompt.
- Record model/provider, visible model identifier, date, available settings, and whether tools or memory were enabled.
- Run the same prompt under matched conditions when comparing systems.
- Repeat variable or surprising results. A suggested minimum is three runs per condition for exploratory work; larger samples are needed for stronger claims.
- Preserve complete outputs where allowed, or a privacy-safe excerpt with a note explaining omissions.
- Score against the rubric before writing conclusions.
- Record disagreements and ambiguous cases.
- Where practical, ask a second human evaluator to score anonymized outputs without knowing which model produced them.

## Analysis

Report counts, proportions, examples, and uncertainty. Avoid ranking models from tiny or unmatched samples. Do not treat repeated prompts to the same model as fully independent observations. Separate model differences from differences in system prompts, tools, memory, settings, and provider policies.

## Consciousness boundary

This project may investigate memory, self-description, continuity, self-monitoring, and other observable behaviors relevant to theories of cognition. These tests cannot establish subjective experience or consciousness. Any consciousness-related interpretation must be clearly labeled as philosophical or theoretical and kept separate from measured behavior.

## Milestones

- M0: Publish protocol and initial test set.
- M1: Pilot one model on all initial tests; document usability problems.
- M2: Revise and freeze protocol version 1.0.
- M3: Run matched comparisons across at least two available systems, if access permits.
- M4: Seek independent review and replication.
- M5: Consider a lightweight automated runner after the manual process is reliable.

## Current state

M0 framework documents are being established. No pilot results, comparative results, or validated conclusions exist yet.
