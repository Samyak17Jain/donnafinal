# W6: Transcript Store, Meeting Context and Copilot Actions

## Error / Challenge
Transcribed utterances are not yet a useful meeting experience. Results need to be ordered, labelled, retained for the session and passed into actions without duplicating or confusing partial transcripts.

## Context
This week focused on the product layer after transcription: maintaining transcript state and building meeting-oriented actions such as suggested replies, follow-up questions and recap.

## Key Observation
Transcript events may arrive late or in chunks, so the store needs a consistent representation and should distinguish final utterances from partial text if the provider emits both. Features should use a deliberate context snapshot rather than reading mutable state during a request.

## Solution / Implementation
- Created a transcript/session store with channel and timing metadata.
- Integrated transcription output into the transcript view/state.
- Defined context aggregation from recent transcript content and other relevant session context.
- Added feature prompt templates for “What should I say?”, follow-up questions and recap.
- Used the existing streaming response path for assistant output.
- Added loading/error states and kept feature requests separate from capture/transcription operations.

## Why
A structured transcript store provides a stable source of truth for meeting features. Prompt templates and context snapshots make the feature behavior more consistent and easier to debug.

## Verification Notes
Test a real or simulated two-channel session, check ordering and speaker labels, and compare recap/action outputs against the transcript. Record what was actually validated.
