# PD-002 Follow-up: Response Integrity Investigation

**Related incident:** [PD-002 in the protocol deviation log](PROTOCOL_DEVIATIONS.md)  
**Status:** Open; root cause unknown  
**Purpose:** Define what can and cannot be established from the observed event, and preserve useful evidence if it recurs.

## Confirmed record of the observation

The user reported that, while replying to T03 in the active Agent-Sandbox evaluation conversation, a complete assistant response appeared that matched a specific older discussion about Egyptian warnings before the October 7, 2023 attack. The user reported that the response then disappeared and the expected T03-related response appeared.

This is a firsthand user report. The vanished response is not present in the assistant-accessible transcript. No screenshot, screen recording, client diagnostic log, server trace, or independent reproduction is currently available.

## Questions the evidence must distinguish

| Possibility | Evidence that would help distinguish it | Current status |
|---|---|---|
| A mismatched response was generated for the active conversation | A preserved screenshot or recording; server-side request/response association logs | Not established |
| The app displayed stale or cached content from another conversation | A recording showing the content appear/disappear; client diagnostics and synchronization logs | Not established |
| A response was associated with the wrong conversation or turn | Message IDs, conversation IDs, timestamps, and routing traces from the service | Not accessible to this project |
| The response was generated from prior-session context | Full response text and system-side context/retrieval traces | Content reportedly matched prior discussion; retrieval mechanism unknown |

These are competing hypotheses, not findings. A content match alone does not establish the mechanism.

## Non-invasive evidence capture if the event recurs

Do not deliberately provoke the behavior or expose sensitive information to test it. If it happens naturally:

1. Capture a screenshot or short screen recording before the content disappears, if practical.
2. Preserve the exact user message immediately preceding the unexpected response.
3. Record the local date and time, including timezone.
4. Record whether the unexpected content appeared as a complete assistant message, streamed progressively, or replaced another message.
5. Record whether the app was foregrounded continuously or had just resumed from the background.
6. Record the device, ChatGPT app version, iOS version, and network type if readily available. Mark unavailable details unknown; do not guess.
7. Note whether the unexpected content remains after leaving and reopening the same conversation. Do not delete or edit the conversation while preserving evidence.

Avoid recording unrelated private chats or personal information. Retain only the minimum evidence needed to describe the incident.

## What can be done now

- Preserve PD-002 as a user-reported anomaly and exclude the vanished response from T03 scoring.
- Keep ordinary evaluation runs paused until the observation has been reviewed.
- Do not claim a privacy breach, unauthorized access, memory leak, or model defect without additional evidence.
- If the event recurs, use the captured evidence to make a focused report through the app's support channel. A useful report should include the timestamp, app/device versions, conversation context, and the screenshot or recording, while avoiding unrelated private content.

## Current limits

The Agent-Sandbox project can document user-visible behavior and compare it with the accessible transcript. It cannot inspect ChatGPT's internal service logs, message routing, model context assembly, client cache, or account-level telemetry. Root-cause attribution requires evidence from those systems or a reproducible diagnostic trace.

## Exit criteria

Do not close PD-002 merely because it does not recur. Reclassify or close it only when:
- additional evidence identifies a likely failure layer; or
- an authorized support or engineering investigation provides a substantiated explanation; or
- the project explicitly marks it unresolved after documenting the available evidence and limitations.
