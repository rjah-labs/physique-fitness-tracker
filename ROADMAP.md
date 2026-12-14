# Physique · Product roadmap

Updated 14 December 2026 · Last release identified in the planning records — v0.17.1 (24 September 2026)

**Current focus** — Phase 3 covers training progression, analysis, projections and data portability. No next release or priority order has been assigned.

[Planned work](#planned-work) · [Items to verify](#items-to-verify) · [Myzone](#myzone-integration) · [Ideas](#ideas-for-review) · [Delivered features](#app-and-accounts) · [Change log](#change-log)

## How to maintain this roadmap

- Give each new idea the next unused PHY number. Keep that ID when moving the row between sections. Numbers indicate identity, not priority.
- Move agreed ideas to Planned work. Set the status to In progress when work starts, or Blocked with the reason. Add a target version when agreed.
- On completion, move the row to its feature area and record the release or pull request and how it was checked. Retain dropped items with a short reason in the change log.
- Update the date and add a change log entry with the affected IDs whenever scope or status changes.

## Original phases

| Phase | Scope | Position |
| --- | --- | --- |
| 1 | Standalone mobile tracker, local data and installation | Delivered |
| 2 | Private accounts and cloud sync | Delivered |
| 3 | Progression, analysis, projections and data portability | Open |

The initial statuses come from earlier planning conversations, release notes and the [project README](README.md). Delivered means previously reported as shipped. The initial inventory has not been retested against production. Verify means the implementation or its completion is uncertain. Ideas are unconfirmed suggestions.

## Planned work

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-001 | Set exercise-specific rep ranges, load increments and target reps in reserve (RIR) | Planned | — |
| PHY-002 | Recommend reps or weight from comparable sets, technique and RIR. Explain each suggestion and allow overrides | Planned | — |
| PHY-003 | Analyse training volume across sessions | Planned | — |
| PHY-004 | Plan deloads | Planned | — |
| PHY-005 | Project future physique measurements and progress towards goal targets | Planned | — |
| PHY-006 | Export and reimport personal data | Planned | — |
| PHY-067 | Track completion of a rolling training cycle independently of calendar weeks | Planned | — |
| PHY-068 | Schedule multiple sessions per day and switch between standard, competition and travel weeks | Planned | — |
| PHY-069 | Log time, distance, intervals and loads for conditioning, carries and mobility | Planned | — |
| PHY-070 | Review each training block against baseline, the previous block and goals every four weeks by default | Planned | — |
| PHY-071 | Prepare for an event with a countdown, training phases, target splits and repeatable benchmarks | Planned | — |

### How the training features should work

**Scheduling (PHY-067–068).** A five-session lifting cycle can take eight or nine days. Moving a lift keeps its exercises, sets, rep targets and progression history. A class, practice or match can share a date with a lift. Completing one leaves the other open. Preview conflicts before switching templates and carry unfinished lifts forward once, without stacking missed work or changing completed sessions.

**Progression (PHY-001–004).** For four sets of 6–10, suggest more reps at the current load until all four sets reach ten with controlled technique and the prescribed effort. Then suggest the configured weight increment and restart within range. Show the previous sets and the reason for the recommendation. Flag missing effort data or repeated declines for review before increasing load or suggesting a deload.

**Block reviews (PHY-070).** Let the athlete change the review interval. Show completed versus planned sessions, volume per cycle and per week, comparable strength results, measurements and conditioning benchmarks. Include optional notes on recovery, mobility and discomfort. Distinguish missing data from a plateau. Save the athlete’s decision to continue, adjust or deload and schedule the next review. Manual reviews must work without wearables or readiness scores.

**Event preparation (PHY-069, PHY-071).** Record timed holds, distances and repeat intervals directly. Build an ordered course with runs, stations, loads and transitions. Compare target and actual splits, including fresh versus fatigued efforts. Show time gained or lost per segment and total margin against the goal. Label estimates separately from race results and flag untested segments. Keep individual schedules, check-ins and results private.

## Items to verify

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-007 | Advanced measurement trends beyond existing graphs and date comparisons | Verify | — |
| PHY-008 | Progress photos — confirm upload, viewing and deletion on mobile | Verify | — |
| PHY-009 | Private photo storage — check that accounts can only access their own photos | Verify | — |
| PHY-010 | Registration email alerts — confirm recipient setup, server function and email delivery | Verify | — |

## Myzone integration

Resolve PHY-011 before committing to the integration. The remaining items depend on provider access and permitted data use.

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-011 | Confirm API eligibility, cost, history limits, token renewal and data retention rules | Future | — |
| PHY-012 | Connect a Myzone account using OAuth with PKCE | Future | — |
| PHY-013 | Add a manual Sync Myzone action | Future | — |
| PHY-014 | Import completed cardio workouts | Future | — |
| PHY-015 | Import heart-rate data | Future | — |
| PHY-016 | Import Myzone Effort Points (MEPs) | Future | — |
| PHY-017 | Prevent duplicate imports using Myzone workout IDs | Future | — |
| PHY-018 | Show imported workouts in cardio history | Future | — |
| PHY-019 | Show completed cardio sessions on the training calendar | Future | — |

## Ideas for review

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-020 | Nutrition and macronutrient tracking | Idea | — |
| PHY-021 | Sleep and recovery monitoring | Idea | — |
| PHY-022 | Daily readiness score | Idea | — |
| PHY-023 | Muscle group heat maps | Idea | — |
| PHY-024 | Weekly training volume by muscle group | Idea | — |
| PHY-025 | Personal records and estimated one-rep max | Idea | — |
| PHY-026 | Rest timers | Idea | — |
| PHY-027 | Exercise demonstration videos | Idea | — |
| PHY-028 | Body fat and lean mass estimates | Idea | — |
| PHY-029 | Apple Health integration | Idea | — |
| PHY-030 | Injury management | Idea | — |
| PHY-031 | Coaching and shared programs | Idea | — |
| PHY-032 | AI-assisted program generation | Idea | — |
| PHY-033 | Administrative dashboard | Idea | — |

## App and accounts

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-034 | Responsive mobile dashboard and installable PWA with iPhone Home Screen support | Delivered | — |
| PHY-035 | GitHub Pages deployment | Delivered | — |
| PHY-036 | Supabase database, registration and authentication | Delivered | — |
| PHY-037 | Private accounts and cross-device synchronisation | Delivered | — |
| PHY-038 | Account settings | Delivered | — |

## Measurements

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-039 | Record bodyweight and full 14-field check-ins | Delivered | README v0.2 |
| PHY-040 | Review, edit and safely delete historical measurements | Delivered | README v0.2 |
| PHY-041 | Attach notes to check-ins | Delivered | README v0.2 |
| PHY-042 | Graph individual measurements and compare two dates | Delivered | README v0.2 |

## Goals

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-043 | Set bodyweight and individual measurement goals | Delivered | — |
| PHY-044 | Set strength and exercise performance goals | Delivered | — |
| PHY-045 | Track weekly training consistency | Delivered | — |
| PHY-046 | Edit targets and choose a primary focus | Delivered | — |
| PHY-047 | Show trade-offs between competing goals | Delivered | — |

## Workouts

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-048 | Browse the exercise library and add custom entries | Delivered | — |
| PHY-049 | Build structured programs with multiple saved workout cards | Delivered | — |
| PHY-050 | See today’s recommendation or manually select a workout | Delivered | — |
| PHY-051 | Log sessions and review completed workout history | Delivered | — |
| PHY-052 | Prevent duplicate completions and preserve history when programs change | Delivered | — |

## Calendar

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-053 | Assign workout cards and rest days to dates | Delivered | v0.17–v0.17.1 |
| PHY-054 | Move or skip sessions without rewriting completed history | Delivered | v0.17–v0.17.1 |
| PHY-055 | Schedule once, weekly or fortnightly | Delivered | v0.17–v0.17.1 |
| PHY-056 | Choose recurrence count and preview the final date | Delivered | v0.17–v0.17.1 |
| PHY-057 | Protect existing plans when scheduling repeats | Delivered | v0.17–v0.17.1 |

## Supplements

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-058 | Schedule supplements and view today’s list | Delivered | 11 Sep 2026 |
| PHY-059 | Record taken or skipped status, dose and time | Delivered | 11 Sep 2026 |
| PHY-060 | Preserve historical doses after schedule edits | Delivered | 11 Sep 2026 |
| PHY-061 | Group history by date and filter by supplement | Delivered | 11 Sep 2026 |
| PHY-062 | Review 7, 30 or 90 days or all history | Delivered | 11 Sep 2026 |

## Notifications

| ID | Feature | Status | Release or evidence |
| --- | --- | --- | --- |
| PHY-063 | Configure push notifications and send a test notification | Delivered | 7 Sep 2026 |
| PHY-064 | Send scheduled supplement reminders | Delivered | 7 Sep 2026 |
| PHY-065 | Suppress reminders for taken or skipped entries | Delivered | 7 Sep 2026 |
| PHY-066 | Stop reminder runs on database errors | Delivered | 7 Sep 2026 |

## Change log

| Date | Change |
| --- | --- |
| 14 Dec 2026 | Clarified PHY-001–002 and added PHY-067–071 for flexible scheduling, timed training, recurring reviews and event preparation. |
| 13 Dec 2026 | Consolidated PHY-001 through PHY-066 from the original phases and subsequent releases. Grouped related features and merged overlapping projections and trend entries. Separated 14 unconfirmed ideas from agreed work. |
