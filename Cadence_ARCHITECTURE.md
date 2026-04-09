# Cadence — High-Level Architecture

## 1. Architecture Goals

- Minimal budget
- Android-first
- Fast perceived performance
- Auth from day one
- Scheduled reminders
- Future ability to support more users
- Low operational complexity

## 2. Architecture Style

Use an authenticated, local-first mobile architecture with cloud sync.

This means:

- the app authenticates users against a backend
- the app stores working data locally on device
- the UI reads and writes locally for fast response
- data syncs to the cloud in the background
- reminders are scheduled locally on the device

This avoids the sluggishness of a purely cloud-dependent app while preserving backup and future scalability.

## 3. Recommended Stack

### Mobile
- React Native
- Expo

### Auth
- Supabase Auth

### Local persistence
- SQLite on device

### Cloud persistence
- Supabase Postgres

### Backend logic
- Supabase Edge Functions

### Notifications
- Expo local notifications for MVP

### AI
- OpenAI API
- backend-mediated calls through Edge Functions

## 4. Logical Component Diagram

```text
[Android App - React Native / Expo]
    |
    +--> [Auth Client]
    |         |
    |         v
    |    [Supabase Auth]
    |
    +--> [Local Data Store - SQLite]
    |         |
    |         +--> routines
    |         +--> routine_steps
    |         +--> routine_runs
    |         +--> step_runs
    |         +--> achievements
    |
    +--> [Reminder Scheduler]
    |         |
    |         v
    |    [Local Scheduled Notifications]
    |
    +--> [Sync Engine]
              |
              v
        [Supabase Postgres]
              |
              +--> [Edge Functions]
              |         |
              |         +--> streak calculation
              |         +--> AI orchestration
              |
              +--> [OpenAI API]
```

## 5. Why Local-First

Routine apps are interaction-heavy and latency-sensitive.

Typical user actions:
- open routine
- check off step
- skip a step
- start a run
- update progress

These should feel instant.

If every action depends on the network, the app feels slower and more fragile. Local-first gives:
- faster perceived performance
- resilience when connectivity is poor
- simpler UX
- better battery/network behavior

## 6. Core Architectural Layers

## 6.1 Presentation Layer
Responsibilities:
- screens
- navigation
- components
- routine execution UI
- onboarding UI
- stats UI

Should not directly know whether storage is local or remote.

## 6.2 Domain / Application Layer
Responsibilities:
- routine execution rules
- streak calculations
- completion scoring
- step ordering logic
- AI request preparation
- validation rules

This is the business logic of the app.

## 6.3 Data Access Layer
Responsibilities:
- read/write local data
- sync cloud data
- hide persistence details from the rest of the app

Important abstraction:

Define repository interfaces such as:
- RoutineRepository
- RoutineRunRepository
- SuggestionRepository

The rest of the app should depend on interfaces, not implementation details.

## 7. Data Flow

## 7.1 Normal usage
1. user opens app
2. app authenticates user
3. app loads routines from local DB
4. user edits or runs routines
5. changes are written locally immediately
6. sync engine pushes changes to cloud in background

## 7.2 AI suggestion flow
1. user asks for a suggestion
2. app gathers routine data + recent usage data
3. app sends request to backend function
4. backend constructs constrained AI prompt
5. AI returns structured response
6. app displays suggestion
7. user applies or ignores suggestion
8. suggestion result is stored

## 7.3 Reminder flow
1. user enables reminder on routine
2. app schedules local notification on device
3. routine fires at configured time
4. user opens app from notification
5. routine execution screen opens

## 8. Core Data Model

## 8.1 Users
- id
- email
- display_name
- timezone
- created_at

## 8.2 Routines
- id
- user_id
- title
- category
- active
- created_at
- updated_at

## 8.3 Routine Steps
- id
- routine_id
- title
- notes
- step_order
- estimated_minutes
- is_required
- created_at
- updated_at

## 8.4 Routine Runs
- id
- routine_id
- user_id
- started_at
- completed_at
- status
- completion_score

## 8.5 Step Runs
- id
- routine_run_id
- routine_step_id
- status
- completed_at
- skipped_reason

## 8.6 Achievements
- id
- user_id
- type
- awarded_at

## 8.7 AI Suggestion History
- id
- user_id
- routine_id
- prompt_type
- input_snapshot
- suggestion_output
- accepted
- created_at

## 9. Sync Strategy

MVP sync should be simple.

Principles:
- local writes happen first
- background sync pushes local changes to cloud
- cloud is source of backup and account continuity
- if conflict resolution is needed, prefer simple “last updated wins” for MVP

Do not build a sophisticated sync engine unless usage proves it is needed.

## 10. Security

- all cloud data is scoped per user
- use row-level security in Supabase
- never expose AI keys in the client
- call AI via backend function
- use standard mobile session handling
- keep logs free of sensitive private user content where possible

## 11. AI Architecture Constraints

AI should be narrow and structured.

Good use cases:
- generate starter routine
- shorten routine
- identify likely failure points
- suggest optional vs required steps
- create fallback routine

Avoid in MVP:
- open-ended therapy or life coaching
- long conversational memory
- autonomous routine changes without approval

Return structured JSON such as:
- recommendation_type
- explanation
- suggested_edits
- fallback_routine
- confidence

## 12. Scalability Notes

This architecture supports future scaling because:
- auth already exists
- cloud storage already exists
- local-first UX protects performance
- repositories abstract persistence
- AI is server-mediated
- reminders work without backend complexity

Migration path later:
- add iOS
- add shared routines
- add web dashboard
- add push notifications from backend
- add subscription/paywall
