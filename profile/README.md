<p align="center">
  <img src="https://raw.githubusercontent.com/preqo-app/.github/main/profile/preqo-wordmark-animated.svg" alt="PREQO" width="420">
</p>

<h3 align="center">Plan • Study • Excel</h3>

<p align="center">A free study planner that moves your missed sessions and tells you why.</p>

---

## The problem

A lab overruns or you skip one session, and the whole study plan falls apart. PREQO repairs the plan instead.

## Who it's for

Engineering students with fixed college timetables.

## Features

**First release**
- Logo opening screen and a greeting by name and time of day
- Timetable with locked lectures, labs, meals and sleep
- Study sessions with a timer
- Buffer time kept for recovery
- "I missed this" rescheduling with a reason
- A clear warning when a session cannot fit
- Works without internet

**Next**
- Subject templates and a topic map
- Quizzes that adjust topic priority

**Later**
- Flashcards, web dashboard, syllabus reading, assistant

## How the scheduler decides

```
urgency  = 1 / (1 + days_until_exam / 7)
priority = 0.5 x urgency + 0.3 x unit_weight + 0.2 x (1 - quiz_accuracy)
```

It tries buffer time first, never moves locked blocks, respects your study hours and daily limit, and explains every move.

## Tech stack

| Part | Technology |
|---|---|
| Android app | Kotlin 2.5.0, Jetpack Compose (BOM 2026.12.00), Material 3 |
| Phone storage and sync | Room 3, WorkManager |
| Build | Android Gradle plugin 9.5.3, Gradle 9.9.4 |
| Android support | API 26 and above, targets Android 17 |
| Backend | Python 3.15, FastAPI, Pydantic |
| Database | PostgreSQL 19, SQLAlchemy, Alembic |
| Sign-in | Google, through Firebase Authentication |
| AI (later) | Gemini API, backend only |
| Web (later) | Next.js, React, Tailwind CSS |

## Architecture

```mermaid
flowchart LR
  subgraph Phone
    UI[Compose screens] <--> S[Scheduler]
    S <--> DB[(Room database)]
    DB <--> W[Sync worker]
  end
  W <-->|HTTPS| API[FastAPI]
  API <--> PG[(PostgreSQL)]
  API -.later.-> AI[Gemini]
  Web[Web dashboard, later] -.-> API
```

## Repositories

| Repository | Contents | Visibility |
|---|---|---|
| `.github` | This page and templates | Public |
| `preqo-android` | Android app and scheduler | Private |
| `preqo-backend` | API server | Private |
| `preqo-content` | Subject templates | Private |
| `preqo-web` | Web dashboard (later) | Private |
| `preqo-docs` | Internal documents | Private |
| `preqo-infra` | Deployment settings (later) | Private |

## Roadmap

| Weeks | Goal |
|---|---|
| 1–3 | Timetable, sessions, rescheduling |
| 4–5 | Topic map and quizzes |
| 6–7 | Campus pilot |
| 8–10 | Web dashboard and sync |
| 11+ | Extra features, based on pilot results |

## Privacy

We plan to collect only what the app needs. No phone number, address, date of birth or location. Data is shared with our server only after consent.

## Contributing

1. Create a branch
2. Open a pull request
3. Wait for the team lead's review

Never commit passwords, keys or real student data.

## Status

Early development. The app is not released yet.

## Team

A team of six B.Tech students, led by [Mohammad Baqir Ansari](https://github.com/mohammadbaqiransari).
