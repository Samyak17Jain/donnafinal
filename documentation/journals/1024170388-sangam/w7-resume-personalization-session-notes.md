# W7: Resume-Aware Context, Personalization and Session Notes

## Error / Challenge
Generic meeting assistance can miss the user's background and the goals of a particular interview or meeting. Session context should be useful but bounded, and sensitive documents should not be retained or included indiscriminately.

## Context
This week focused on adding optional personalization from resume/profile context and interview-oriented preparation, while supporting session notes and persistence.

## Key Observation
Resume extraction varies by file type and formatting. Extracted text may be noisy, and adding an entire document to every prompt wastes tokens and may expose irrelevant details. Personalization should be selective and user-controlled.

## Solution / Implementation
- Designed document parsing for supported resume formats (PDF and DOCX), with extraction validation and fallback/error handling.
- Separated profile/resume context from live meeting transcript context.
- Added interview-context preparation and prompt tailoring based on relevant profile information.
- Implemented or planned session persistence and notes with clear session boundaries.
- Applied context limits and selected relevant profile details instead of blindly attaching full documents.
- Considered deletion, local storage, and consent expectations for profile/session data.

## Why
Separating profile, interview and live-session context keeps prompts more focused and gives the user control over personalization. It also makes parsing and persistence failures easier to isolate.

## Verification Notes
Validate extraction against actual sample documents, review the generated context for correctness, and record the storage behavior and implemented deletion controls.
