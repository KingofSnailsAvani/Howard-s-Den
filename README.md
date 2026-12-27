# Howard’s Den 🦝

A fantasy-themed daily companion for habits, personal health tracking, focus, and day-to-day routines.

## Development checkpoint — 2026-12-27

The first integration candidate is prepared and tested independently of the Android host. **This is not a released APK.**

| Feature | State |
|---|---|
| Daily habit and task model | Candidate tested |
| One-tap hydration logging, undo and reload | Candidate tested |
| Opt-in health trends and accessible graphs | Candidate tested |
| ADHD rescue mode, tiny steps, focus and pause/resume | Candidate tested |
| Existing app integration and migration | In progress |
| Signed in-place release and device verification | Pending |
| Shared routine ownership and duplicate prevention | Read-only projection candidate tested; migration pending |
| Realistic fantasy companion artwork and widgets | Planned |

67 independent behavioral tests/assertions passed across the feature candidates, including the read-only routine projection. These are component checks, not device or full-app tests.

## Release requirements

- Preserve the existing Android package identity, signing certificate and saved data.
- Do not create a duplicate app or require uninstalling an existing version.
- Use opt-in local health data and make missing data visibly distinct from zero.
- Keep the existing update connection and artwork intact unless intentionally revised.
- Verify the signed artifact and actual installation separately.

Private build artifacts, signing material and personal logs are not published in this repository.
