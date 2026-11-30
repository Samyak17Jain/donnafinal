# W6: Cloud Speech-to-Text Integration and Chunked Utterance Uploads

## Error / Challenge
Speech capture alone does not produce usable meeting context. Audio must be segmented, submitted to a transcription provider, and handled without blocking the capture loop or losing channel identity.

## Context
The capture pipeline produces bounded utterances for “You” and “Them”. This week’s platform work focused on connecting those utterances to cloud transcription services and making provider errors observable.

## Key Observation
Transcription requests should operate on complete utterances or deliberate chunks rather than an uncontrolled continuous upload. Provider credentials, supported audio formats, limits, latency and response structures differ, so the adapter must normalize them.

## Solution / Implementation
- Created an STT service boundary for provider-specific transcription.
- Prepared chunked utterance uploads for Whisper-compatible and Gemini-supported workflows, subject to the provider’s actual API capabilities.
- Added validation for audio payloads and surfaced timeout, authentication, restricted-key and provider-response errors.
- Preserved speaker/channel labels and timestamps where available when returning transcription results.
- Kept credentials in the application settings layer rather than embedding them in request payloads or logs.

## Why
A normalized transcription interface allows the product layer to consume transcripts without depending on a particular vendor. Chunking and error handling also make retries and partial failures easier to reason about.

## Verification Notes
Document which provider and endpoint were actually tested, the audio format accepted, and whether timestamps/channel labels were returned. Avoid claiming simultaneous two-channel transcription unless it was demonstrated.
