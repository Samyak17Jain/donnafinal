# W5: Microphone Capture, PCM Processing and System-Audio Loopback

## Error / Challenge
Capturing audio reliably across devices and operating systems is not equivalent to receiving a single audio stream. Microphone and system audio have different permission paths, sample formats and availability, and raw browser audio is not immediately suitable for speech recognition.

## Context
This week focused on the platform-side capture pipeline: acquiring microphone audio in the renderer, converting it into a predictable format, and exploring system-audio loopback as a separate channel. The intended downstream format was mono PCM at 16 kHz for speech-processing compatibility.

## Key Observation
The capture source can report a sample rate and channel layout that differ from the format expected downstream. Sending raw buffers without conversion, channel normalization or bounded buffering can result in inconsistent audio and unnecessarily large payloads. System loopback is also platform-dependent; Windows support is the primary target, while macOS requires a different capture path and may not provide audio through the same API.

## Solution / Implementation
- Acquired microphone input through `getUserMedia` and kept capture isolated from UI state.
- Used an AudioWorklet/PCM processing path to convert audio to mono and resample to 16 kHz.
- Added WAV encoding utilities for utterance/chunk payloads.
- Investigated display capture with audio for the separate “Them” channel, with platform capability checks and clear fallback behavior.
- Kept capture buffers bounded and designed channel labels to distinguish “You” from “Them”.

## Why
A normalized, labelled capture interface reduces coupling between audio hardware and later VAD/STT stages. Explicit capability handling avoids treating unsupported loopback as a universal failure.

## Verification Notes
Record the actual device, OS, sample rate, channel count, and loopback behavior observed during testing before treating this entry as a completed test report.
