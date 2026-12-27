# Howard’s Den 🦝

A fantasy-themed daily companion for habits, personal health tracking, focus, and day-to-day routines.

## Development checkpoint — 2026-12-27

Howard’s Mansion 4.1 integrates the initial four feature candidates. The existing development build reports 55 component checks passed; a device receipt confirms 4.1 installed. Saved-data preservation and actual rendering performance still require device verification.

| Feature | State |
|---|---|
| Daily habit and task model | Candidate tested |
| One-tap hydration logging, undo and reload | Candidate tested |
| Opt-in health trends and accessible graphs | Candidate tested |
| ADHD rescue mode, tiny steps, focus and pause/resume | Candidate tested |
| Existing app integration of four initial features | Complete |
| Signed in-place release and device verification | Installation confirmed; saved-data check pending |
| Shared routine ownership and duplicate prevention | Read-only projection and local verification candidates tested; migration pending |
| Realistic fantasy companion artwork and widgets | Graphics recovery build 4.2.1 available; device performance and widget checks pending |

77 independent behavioral tests/assertions passed across feature candidates, including the read-only routine projection and local-only migration verification. These are component checks, not device or full-app tests.

## Release requirements

- Preserve the existing Android package identity, signing certificate and saved data.
- Do not create a duplicate app or require uninstalling an existing version.
- Use opt-in local health data and make missing data visibly distinct from zero.
- Keep the existing update connection and artwork intact unless intentionally revised.
- Verify the signed artifact and actual installation separately.

Private build artifacts, signing material and personal logs are not published in this repository.
