# Future Improvement Roadmap

The following are proposed improvements, not features that should be assumed to exist in the current workflow.

## Priority 1 — Reliability and data integrity
- Replace the hard-coded scheduled date with a date input or schedule configuration.
- Add a timezone-aware scheduled-time field.
- Add duplicate detection before appending rows, using a stable unique ID.
- Add error branches and retry logic for Gemini, Pollinations, Gmail, Drive, and Sheets.
- Add a final verification step that checks all three image URLs before updating the sheet.
- Log failed items and allow safe retries without regenerating successful content.

## Priority 2 — Better approval experience
- Include topic, captions, and image previews in the approval message where supported.
- Record reviewer identity, approval result, and response timestamp in the spreadsheet.
- Add a revision loop so a reviewer can request caption changes instead of only approving or declining.

## Priority 3 — Content quality
- Add platform-specific caption length and formatting validation.
- Add a brand-voice review step.
- Add checks for unsupported statistics, prohibited claims, spelling, and missing calls to action.
- Add image prompt templates and optional image review before Drive upload.

## Priority 4 — Operations and monitoring
- Add structured error notifications.
- Keep execution logs and a run ID in the calendar.
- Add a cleanup policy for old test images.
- Add a dashboard for planned, approved, rejected, and failed posts.

## Priority 5 — Scheduling and publishing
- Add a scheduled trigger that checks approved calendar rows whose scheduled date/time has arrived.
- Keep publishing separate from content generation and approval.
- Before integrating LinkedIn, Instagram, or X, verify each platform's current API access, permissions, terms, and account requirements.
- Do not assume that API access or an OAuth scope automatically grants permission for every automated publishing use case.

## Suggested development order

1. Finish and verify the current Google Sheets Update Row stage.
2. Make date/time configurable.
3. Add duplicate prevention and error handling.
4. Improve approval logging.
5. Add a scheduler for reminders or internal workflow steps.
6. Research platform publishing requirements before implementing any publisher.
