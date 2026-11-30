# W5: Voice Activity Detection and Utterance Segmentation

## Error / Challenge
Audio arrives continuously, but meeting features need discrete utterances. Treating every audio buffer as an independent input would fragment speech and create excessive downstream work.

## Context
This week focused on the product-side audio processing boundary: detecting speech activity, buffering short periods before speech starts, and turning streams into bounded utterances labelled by channel.

## Key Observation
A VAD decision can flicker near speech boundaries. Without pre-roll, the first syllable may be cut off; without a trailing silence threshold, utterances may never close or may be split too aggressively. Buffers must also have a maximum duration and memory bound.

## Solution / Implementation
- Integrated VAD decisions into a segmentation state machine.
- Added pre-roll buffering to preserve audio immediately preceding speech detection.
- Used configurable silence duration to close utterances and a maximum utterance length to bound memory.
- Kept microphone and system audio channels independently labelled (“You” and “Them”).
- Defined an utterance payload containing channel identity and relevant timing/format metadata.
- Considered edge cases such as stream interruption, permission loss and empty/noisy segments.

## Why
Segmentation turns a live stream into manageable units for STT and context processing. Channel separation also prevents the meeting transcript from losing speaker-source information.

## Verification Notes
Test with silence, short phrases, long speech, noisy surroundings and interrupted streams. Note actual threshold values and observed false starts/false endings after testing.
