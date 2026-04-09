# Cadence — MVP PRD

## 1. Overview

Cadence is a mobile productivity app focused on helping users create, follow, and improve repeatable routines such as morning routines, evening shutdown routines, bedtime routines, workout prep, and deep work startup rituals.

The product is designed to be the opposite of social media. Its goal is not to maximize time in app. Its goal is to help users get into action quickly, complete routines consistently, and improve them over time.

## 2. Problem

People struggle to establish routines because:

- intention is easy, repetition is hard
- generic todo apps are too loose
- rigid habit apps are too prescriptive
- most productivity tools optimize for engagement, not follow-through
- users often fail because routines are too long, poorly sequenced, or unrealistic

## 3. Vision

Help users build routines they can actually stick to by combining:

- fully customizable routines
- low-friction execution
- lightweight gamification
- psychology-informed design
- AI suggestions that improve routine quality over time

## 4. Product Principles

- Action over engagement
- Calm UX over noisy UX
- Flexible over rigid
- Helpful over addictive
- AI as coach, not chatbot wallpaper
- Recovery over punishment

## 5. Target Users

Initial audience:

- people trying to build morning and nightly routines
- busy professionals
- users who want structure without full life-planner overhead
- users who dislike manipulative productivity apps

## 6. Goals

### Primary goals
- Enable users to create custom routines
- Help users complete routines consistently
- Reduce friction during routine execution
- Help users improve routines based on actual usage

### MVP validation goals
- Users create at least one routine
- Users return to execute routines repeatedly
- Users prefer execution mode to generic checklists
- AI suggestions are perceived as useful

## 7. Non-Goals

Not in MVP:

- social feed
- public community features
- complex avatar/economy systems
- deep journaling
- desktop/web app
- wearable integrations
- advanced coaching programs
- marketplace for routines

## 8. Core Use Cases

### Use Case 1: Create a routine
A user creates a morning routine with ordered steps like:
- drink water
- make bed
- stretch
- vitamins
- review priorities

### Use Case 2: Run a routine
A user taps “Start Routine” and is guided through steps with minimal friction.

### Use Case 3: Improve a routine
A user keeps skipping certain steps. The app recommends changes such as:
- shorten the routine
- move difficult steps later
- make certain steps optional
- create a minimum viable version

## 9. MVP Features

## 9.1 Authentication
Users can:
- sign up
- log in
- log out
- persist account/session across app launches

## 9.2 Onboarding
Users can:
- choose a goal area
- start from blank
- start from a template

Initial templates:
- Morning Routine
- Night Routine
- Workday Startup
- Bedtime Reset

## 9.3 Routine Builder
Users can:
- create a routine
- edit a routine
- delete a routine
- add steps
- edit steps
- reorder steps
- mark steps as required or optional
- set estimated duration
- add notes
- define schedule/reminder times

## 9.4 Routine Execution Mode
Users can:
- start a routine
- see current progress
- complete a step
- skip a step
- snooze a step
- complete the routine
- abandon the routine

Execution mode should feel:
- focused
- calm
- lightweight
- fast

## 9.5 Gamification
Users receive:
- streaks
- completion scoring
- weekly consistency summary
- lightweight milestones/achievements

Gamification rules:
- reward consistency
- do not punish missed days harshly
- avoid childish or noisy mechanics

## 9.6 Insights
Users can see:
- routines completed this week
- completion rate by routine
- most skipped steps
- average completion time
- streak status

## 9.7 AI Suggestions
Users can:
- generate a starter routine
- shorten an existing routine
- ask which steps should be optional
- ask how to improve consistency
- generate a “minimum viable routine”

AI suggestions must be:
- structured
- constrained
- practical
- grounded in actual routine data where possible

## 9.8 Reminders
Users can:
- schedule reminders for routines
- receive local scheduled notifications
- enable/disable routine reminders

## 10. Psychology Design Layer

The app should use lightweight behavior design patterns:

- habit stacking
- implementation intentions
- identity reinforcement
- progress visibility
- activation energy reduction
- fallback/minimum viable routines
- recovery framing after missed days

These should shape UX and suggestions, not become academic content.

## 11. User Stories

- As a user, I want to create custom routines so the app fits my life.
- As a user, I want to run routines step by step so I do not have to think.
- As a user, I want to skip or snooze steps when needed.
- As a user, I want reminders so I remember to start.
- As a user, I want progress tracking so I stay motivated.
- As a user, I want AI suggestions when I keep failing a routine.

## 12. Success Metrics

### Activation
- sign-up completion rate
- percentage of users who create first routine
- percentage of users who execute first routine within 24 hours

### Engagement
- routines completed per user per week
- weekly active users
- D7 retention
- D30 retention

### Routine health
- average routine completion rate
- skip rate by step
- abandonment rate

### AI usefulness
- suggestion request rate
- suggestion acceptance rate
- improvement in completion after suggestion adoption

### Guardrails
- low average minutes spent in app per day
- low notification opt-out rate
- low uninstall rate

## 13. MVP Acceptance Criteria

The MVP is complete when:

- auth works reliably
- users can create and edit routines
- users can create and edit steps
- users can schedule reminders
- users can execute routines with complete/skip/snooze
- streaks and simple stats work
- AI suggestions return structured, useful output
- app state persists reliably across sessions
