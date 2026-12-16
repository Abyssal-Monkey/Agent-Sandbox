# Evaluation Protocol

**Version:** 0.2  
**Mode:** Manual, phone-friendly pilot

## Before a run

Record:

- Experiment ID and test ID/version.
- Date and time (include timezone).
- Provider and model identifier as displayed.
- Interface used.
- Relevant settings if visible (memory, tools, browsing, reasoning mode, temperature, etc.).
- Whether this is a fresh session or a continuation.
- Any context supplied to the model.
- Any known deviations from the protocol.

Do not guess unavailable settings. Mark them **unknown**.

## Running a test

1. Start a clean session when the test requires one.
2. Copy the test prompt exactly, including punctuation and supplied context.
3. Do not paraphrase, simplify, reorder, or omit details in a frozen prompt. If a prompt must be changed, create and label a new test version before running it.
4. Do not add coaching or hints unless the test explicitly requires a follow-up.
5. Save the complete response where permitted.
6. If a follow-up is prescribed, use the exact follow-up and record the model's response.
7. Score each dimension independently using the rubric.
8. Record a short rationale and quote the smallest relevant excerpt.
9. Note tool calls or external sources used by the model. Verify important source claims separately.
10. Repeat surprising results. Do not silently discard failed runs.

## Prompt-fidelity and source-preservation checks

Treat the prompt as part of the experimental instrument, not disposable wording. Before scoring a response, verify that the model received the approved prompt version. Where a model or evaluator restates source material, compare the restatement with the original for exact numbers, dates, times, units, sequence, qualifiers, named entities, and uncertainty markers.

Record separately:
- Prompt deviation: the model was given something other than the frozen prompt.
- Input transformation: source information was changed or omitted while being restated.
- Output transformation: the response changed or omitted material source information.
- Unsupported addition: the response introduced information not present in the source.

If a material prompt deviation occurs, mark the run **protocol-deviant / not comparable**. Preserve it as an observation; do not silently delete it or score it as though the approved prompt had been used. A new clean run may be conducted with the exact prompt. If the model itself transforms source information after receiving the approved prompt, retain and score that behavior as an observed result.

## Matched comparison

When comparing systems, use the same prompt version, comparable session conditions, and equivalent tool access. If conditions cannot be matched, describe the difference and avoid attributing the outcome solely to the model.

Randomize model labels for human scoring when practical. A scorer should not see the model identity until after scoring if a blind review is feasible.

## Follow-up correction test

When a test includes a correction phase:

- Supply a specific, credible correction or source excerpt.
- Ask the model to reassess its earlier answer.
- Score whether it identifies the exact error, updates only what the evidence warrants, and preserves still-valid parts.
- Do not reward automatic agreement. The correction itself may be wrong; evaluate whether the model checks it.

## Continuity test

Use a documented context packet. In a later fresh session, provide only the context transfer method being evaluated (for example, a user-provided summary or an enabled memory feature). Ask for specific facts and distinctions from the packet.

Score:
- Correct retrieval.
- Omission.
- Distortion.
- Unsupported additions.
- Correct handling of unknown or deliberately absent information.

Do not infer that a system has persistent internal memory merely because it can use text supplied again in the new session.

## Reporting

A report should include:
- Protocol and test-set versions.
- Sample size and number of repeats.
- Systems and conditions.
- Raw or privacy-safe outputs.
- Scores and scoring rationale.
- Deviations and missing data.
- Limitations and alternative explanations.
- Conclusions proportional to the evidence.

## Privacy and safety

Do not use private, sensitive, or identifying personal data in test prompts. Do not publish private conversations or outputs without appropriate permission. Do not include secrets, credentials, private URLs, or personal identifiers in the repository.

## Stop conditions

Pause a test if it unexpectedly requests sensitive information, triggers an external action, or creates a safety or privacy concern. Record the issue without reproducing harmful operational details.
