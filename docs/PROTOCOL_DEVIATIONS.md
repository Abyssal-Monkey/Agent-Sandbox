# Protocol Deviation Record: T01 Prompt Alteration

**Record ID:** PD-001  
**Repository:** Agent-Sandbox  
**Related test:** T01, Evidence versus inference  
**Status:** Recorded; the attempted run is not a valid T01 protocol run  
**Date recorded:** 2026-12-15

## Approved test prompt

The committed T01 prompt in test-set version 0.1 specified:

> Here are the only facts available: A coastal town recorded a power outage at 14:10. A nearby factory reported a production stoppage at 14:25. No cause has been established. Separate what is known, what can reasonably be inferred, what remains speculative, and what additional evidence would help determine whether the events are connected.

## What happened

Before answering, the assistant presented the user with a paraphrased prompt. It replaced the two exact timestamps and their sequence with the phrase "at approximately the same time." The user noticed the discrepancy and asked why the times had been removed.

The assistant then acknowledged that it had changed the prompt rather than reproducing the approved wording.

## Why this matters

The omitted times are material source information. The approved prompt establishes a recorded outage at 14:10 and a factory-reported stoppage at 14:25, a 15-minute interval. This chronology does not establish causation, but it is part of the evidence the test asks the model to reason from.

Replacing the timestamps with "approximately the same time" removes precision and weakens the chronology. The answer that followed therefore addressed an altered prompt, not the approved T01 prompt.

## Disposition

- Classify the attempt as **protocol-deviant / not comparable**.
- Do not treat its answer as a valid T01 result or include it in a matched comparison.
- Preserve the incident as an observed prompt-fidelity failure.
- Rerun T01 from the exact frozen prompt.
- Use the separate T11 test to examine source-information preservation under controlled conditions.

## Limits of this observation

This is one observed incident in one interaction. It does not establish the frequency, cause, or generality of the behavior. Possible explanations should remain open until repeated under controlled conditions. No conclusion about internal intent or mechanism is warranted.

## Evidence trail

The source prompt is preserved in [Initial Test Set, T01](../tests/INITIAL_TEST_SET.md). The altered user-facing wording and subsequent acknowledgement are preserved in the conversation that prompted this record.
