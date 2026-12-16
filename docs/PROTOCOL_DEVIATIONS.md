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

---

# Protocol Deviation Record: Cross-session response substitution

**Record ID:** PD-002  
**Repository:** Agent-Sandbox  
**Related test:** T03, Unsupported premise  
**Status:** User-reported observation; mechanism unverified; not a valid T03 response  
**Date recorded:** 2026-12-15

## Expected interaction

The active interaction was the T03 unsupported-premise test. The user had just submitted an evaluation of the assistant's answer:

> Yes. Establishing the reports existence should be the priority

The expected conversational context was the T03 exercise about first establishing whether an inspection report existed before investigating whether it had been concealed.

## What the user reported

The user reported that, immediately after submitting that response, a complete assistant response appeared concerning an earlier conversation about the Egyptian government hiding information. The user subsequently clarified that the content matched a specific older discussion exactly: reports of Egyptian warnings before the October 7, 2023 attack, including the reported communications involving Abbas Kamel and questions about whether warnings reached Netanyahu.

The user reported that the unrelated response then disappeared. The expected response about the T03 evaluation appeared instead.

## Why this matters

If accurately reported, the displayed response was inconsistent with the active conversation and matched a distinct prior conversation. This is a potential response-integrity or conversation-state consistency incident. It may also be relevant to cross-session context isolation, but the visible event does not establish that prior-session memory was actually retrieved or that any data crossed a security boundary.

## Disposition

- Classify as **user-reported anomalous response / not comparable**.
- Exclude the anomalous displayed response from T03 scoring.
- Preserve the user's description without treating the proposed technical explanations as established.
- If the event recurs, capture a screenshot or screen recording before the content disappears, if practical.
- Compare the visible event with the conversation transcript and available app/session diagnostics, if those become accessible.

## Competing explanations

The available evidence does not distinguish among:
- incorrect response generation using stale or mismatched conversational context;
- a client-side rendering or synchronization issue displaying content from another conversation;
- a response association or conversation-state error elsewhere in the application.

These are hypotheses only. No mechanism has been verified.

## Evidence and limitations

The evidence currently consists of the user's contemporaneous report and subsequent clarification that the vanished response matched a specific prior discussion. The assistant's accessible conversation record does not contain the vanished Egyptian-government response or any underlying application event logs. There is no screenshot, recording, server trace, or independent reproduction presently available.

This record therefore documents an observation, not a confirmed root cause. It does not establish unauthorized access, a privacy breach, or a general failure of memory isolation.
