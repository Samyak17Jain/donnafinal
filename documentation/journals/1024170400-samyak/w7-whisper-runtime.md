# W7: Local Whisper Runtime, Sidecar Lifecycle and Model Integrity

## Error / Challenge
Local transcription introduces deployment and lifecycle complexity beyond calling an API: the executable and model must be available, compatible with the host, verified, and managed without spawning overlapping inference processes.

## Context
The goal was to provide an offline transcription option using whisper.cpp, with the runtime and model assets managed independently of the Electron renderer.

## Key Observation
Launching a sidecar for every utterance is wasteful and can create resource contention. A persistent process with a serialized inference queue is a simpler initial architecture when one model/context is shared by both channels. Downloads and runtime setup also need integrity checks and recoverable failures.

## Solution / Implementation
- Designed a pinned runtime preparation and verification workflow.
- Planned checksum verification for fetched runtime artifacts.
- Used a localhost-only sidecar endpoint on loopback with a dynamically selected port.
- Added a serialized inference queue to prevent simultaneous requests from contending for a shared Whisper context.
- Designed model management for catalog selection, resumable download, cancellation and SHA-256 validation.
- Considered graceful sidecar shutdown, process cleanup and clear diagnostics for missing runtime/model assets.

## Why
Separating runtime management, server lifecycle and model management makes offline STT easier to test and maintain. Serialization protects the shared inference context while keeping the architecture extensible.

## Verification Notes
This is a high-risk integration week. Capture the runtime version, selected model, checksum, launch/stop behavior and measured transcription result once tested. Do not report successful offline inference based only on the planned architecture.
