# Cadence — MVP Roadmap

## 1. Roadmap Principles

- Build the narrowest product that proves the core loop
- Prioritize execution over feature count
- Keep infrastructure cheap
- Avoid premature complexity
- Validate usefulness before polishing edge cases

## 2. Core Product Loop

1. create a routine
2. run the routine
3. track progress and consistency
4. improve the routine
5. repeat

The roadmap should focus on strengthening this loop.

## 3. Phase 0 — Product Definition and Design
Duration: 1 week

### Goals
- lock MVP scope
- define user flows
- define core data model
- define AI use cases
- produce wireframes

### Deliverables
- user journeys
- low-fidelity screens
- prioritized backlog
- domain model draft

### Exit Criteria
- clear MVP scope exists
- routine creation flow is defined
- execution mode is defined
- data model is stable enough to build

## 4. Phase 1 — Foundation
Duration: 1 to 2 weeks

### Goals
- set up project
- establish architecture
- integrate auth
- establish local persistence
- establish cloud persistence

### Work Items
- create Expo project
- set up navigation
- set up Supabase project
- implement auth
- set up local SQLite schema
- define repository interfaces
- implement sync scaffolding
- add basic app theming

### Exit Criteria
- user can sign up and sign in
- app boots into authenticated experience
- local data layer works
- cloud connection works

## 5. Phase 2 — Routine Builder
Duration: 2 weeks

### Goals
- allow users to create and manage routines

### Work Items
- create routine screen
- edit routine screen
- delete routine flow
- create step flow
- edit step flow
- reorder steps
- mark required/optional
- set estimated duration
- starter templates

### Exit Criteria
- user can fully define a routine
- routine data persists locally and syncs remotely

## 6. Phase 3 — Routine Execution
Duration: 2 weeks

### Goals
- deliver the app’s core differentiated experience

### Work Items
- start routine flow
- step-by-step execution mode
- complete/skip/snooze step
- progress tracking
- routine completion logic
- routine abandonment logic
- completion score
- streak calculation

### Exit Criteria
- user can run routines reliably
- completion history is stored
- streaks update correctly

## 7. Phase 4 — Reminders and Insights
Duration: 1 to 2 weeks

### Goals
- make routines usable in real life
- add useful feedback loops

### Work Items
- schedule local reminders
- enable/disable notifications
- weekly consistency view
- most skipped steps
- completion trends
- average completion time

### Exit Criteria
- reminders fire correctly
- stats are visible and accurate enough for MVP

## 8. Phase 5 — AI Suggestions
Duration: 1 to 2 weeks

### Goals
- make the product feel smarter without overbuilding AI

### Work Items
- starter routine generation
- shorten routine suggestion
- fallback/minimum viable routine generation
- optional vs required recommendation
- AI response review/apply flow
- suggestion history logging

### Exit Criteria
- users can request practical suggestions
- AI output is constrained and actionable
- users can apply suggestions safely

## 9. Phase 6 — Beta Hardening
Duration: 1 to 2 weeks

### Goals
- improve reliability
- fix rough edges
- prepare for real usage

### Work Items
- bug fixing
- onboarding polish
- error handling
- empty states
- analytics instrumentation
- performance pass
- privacy policy draft
- release checklist

### Exit Criteria
- app is stable enough for personal daily use
- app is stable enough for private beta if desired

## 10. Versioned Release Plan

## v0.1 — Internal Alpha
Scope:
- auth
- routine builder
- local persistence
- basic sync

Goal:
- prove the data model and app skeleton

## v0.2 — Functional MVP Core
Scope:
- routine execution
- completion tracking
- streaks
- local reminders

Goal:
- make the app personally useful

## v0.3 — Intelligent MVP
Scope:
- insights
- AI suggestions
- polish

Goal:
- make the app meaningfully better than a checklist

## 11. Priority Backlog

## P0
- auth
- routine CRUD
- step CRUD
- routine execution
- completion tracking
- local reminders
- streak logic

## P1
- templates
- weekly insights
- most skipped steps
- AI shortening suggestions
- fallback routines

## P2
- advanced analytics
- theme customization
- shared routines
- push notifications from backend
- subscription/paywall
- iOS version

## 12. Recommended Build Order

If building solo, the order should be:

1. auth
2. local DB + repo pattern
3. routine CRUD
4. routine execution
5. streaks/history
6. reminders
7. sync hardening
8. AI suggestions
9. polish

This order maximizes usefulness early and avoids wasting time on bells and whistles.

## 13. MVP Definition of Done

The MVP is done when:

- you can log in reliably
- you can create and edit routines
- you can run routines in a focused flow
- reminders work
- progress and streaks work
- AI can suggest useful improvements
- the app is useful enough for personal daily use
