# HeightMark Constitution

HeightMark shows the user's elevation at a glance. These principles decide what a feature may do.

## Core Principles

### I. Private by Design

Location never leaves the device. The app has no network access, collects nothing, and keeps no
location history. `PRIVACY.md` MUST describe what the app does, and a change that alters what the
app accesses or stores MUST update it.

Rationale: the privacy promise is checkable by anyone reading the source, so it holds only if the
app cannot break it.

### II. No Dependence on Google

The app MUST work the same on de-googled Android as on a certified device. It MUST NOT depend on
Google services or other proprietary libraries, and anyone MUST be able to build it from source.

Rationale: elevation needs nothing Google provides, and one app serves every Android user.

### III. Honest Readings

The app shows only what it knows. A steady number is earned, not assumed. When the reading is
settling, stale, or less certain than usual, the screen says so instead of showing a confident
number.

Rationale: an elevation app is useful only if its number can be trusted at a glance. A confident
wrong number is worse than an honest "not yet".

### IV. Easy on the Battery

The app uses the least power that keeps the reading honest. Sensors that cost power run only while
the reading needs them. A feature that costs more power MUST say what it costs and why.

Rationale: people leave the app open for a whole trip.

### V. Wherever People Go

The app serves people on foot, in vehicles and in aircraft, without favoring one. A change MUST
NOT improve one way of travel at another's expense unless the trade-off is stated and accepted.

Rationale: each way of travel moves through elevation and air pressure differently, and each one
is a real use of the app.

### VI. Accessible to Everyone

Every user, including people who use assistive technology, MUST be able to read and operate the
app in any setting. Accessibility failures fail the build.

Rationale: accessibility found in review gets argued away. Accessibility enforced by the build
does not.

### VII. Every Merge Ships

A merge to `main` is a release. Each change MUST be complete and releasable on its own. Anyone
MUST be able to verify that a release was built from its published source. A bad release is
rolled back with a revert, which ships a new release.

Rationale: users install releases with no review step in between.

## Governance

- This constitution supersedes other project practices. `CLAUDE.md` and other repository guidance
  MUST NOT contradict it.
- Every Spec Kit plan MUST pass the Constitution Check against these principles. A violation MUST
  be justified in the plan's Complexity Tracking table, or the design changes.
- Amendments go through a PR that edits this file and states the reason. The maintainer approves.
- Versioning follows semantic versioning. MAJOR: a principle is removed or redefined. MINOR: a
  principle or section is added or materially expanded. PATCH: wording and clarification.

**Version**: 1.0.0 | **Ratified**: 2026-12-09 | **Last Amended**: 2026-12-09
