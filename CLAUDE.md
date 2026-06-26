# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

`d:\DATN` is an umbrella directory (not itself a git repo) holding two independently-versioned projects for the same **HealthCare (DACN2)** app:

- **`DACN2_FEserver/`** — React Native mobile app (own git repo). Has its own detailed `CLAUDE.md` — read it before working in this folder.
- **`DACN2_BEserver/`** — Spring Boot REST backend (own git repo).

There is **also a second runtime**: an external FastAPI AI inference server (not in this repo) that the Spring Boot backend calls at `http://localhost:8000` for food-image and chat inference.

## Backend (single, Spring Boot)

The app has **one backend**: **Spring Boot** (`DACN2_BEserver/`), serving port 8080 against MongoDB Atlas. Routes have **no `/api` prefix**: `/auth/...`, `/health/...`, `/chat/...`, `/nutrition/...`, `/medication-plans`, `/medications/search`, `/media/...`, `/users/...`, `/ai/...`.

> A legacy Node Express dev server used to live at `DACN2_FEserver/backend/server.js` (with `/api/...` routes). It has been **removed** — the FE now targets Spring Boot route shapes exclusively. If you see `/api/...` references or `npm run backend` mentioned anywhere, they are stale.

## Frontend (DACN2_FEserver) — quick reference

React Native 0.82 / React 19 / TypeScript. See that folder's `CLAUDE.md` for navigation, contexts, path aliases, and theme.

```bash
cd DACN2_FEserver
npm start                # Metro bundler
npm run android          # run on Android emulator
npm run ios              # run on iOS simulator
npm run lint             # ESLint
npm test                 # Jest
npm test -- --testPathPattern=<file>   # single test file
```

API base URL auto-selects by platform and is overridable via the `API_BASE_URL` env var (use the host machine's LAN IP for a physical device). OTP dev bypass code is `123456`.

## Backend (DACN2_BEserver) — Spring Boot

Java 17, Spring Boot 3.5, Maven. Uses the Maven wrapper.

```bash
cd DACN2_BEserver
./mvnw spring-boot:run                       # run (port 8080, override with PORT)
./mvnw clean package                         # build jar -> target/
./mvnw test                                  # all tests
./mvnw test -Dtest=ClassName#methodName      # single test
docker-compose up                            # run via docker-compose.yml
```

Swagger UI is at `/swagger-ui.html`; OpenAPI JSON at `/v3/api-docs`.

> Note: `DACN2_BEserver/README.md` is partly a generic template and is **inaccurate** about the stack — it claims MySQL + Spring Data JPA, but the project actually uses **MongoDB + Redis** (no JPA/SQL). Trust `pom.xml` and `application.properties` over that README.

### Persistence & infra (from `application.properties`)

- **MongoDB Atlas** is the primary store (Spring Data MongoDB, not JPA). DB `healthcare_db`.
- **Redis** backs rate limiting (`RedisRateLimitService`); rate limiting is currently disabled (`ratelimit.enabled=false`).
- **AWS S3** stores chat media and nutrition images via **presigned PUT/GET URLs** — the client uploads directly to S3, the backend only mints URLs (`service/storage`, `MediaController`).
- Most external creds (AWS, Google OAuth, AI token) default to **mock values** so the app boots locally without real secrets.

### Architecture

Standard layered flow: `controller → service → repository (Mongo)`. Packages are organized **by domain** under `com.example.dacn2_beserver`: `auth`, `health`, `ai`, `nutrition`, `user`, `device`, `media`, plus cross-cutting `config`, `security`, `filter`, `exception`, `dto`, `model`.

Key cross-file flows to understand before editing:

- **Auth is OTP- and Google-based, not username/password.** Public endpoints (`SecurityConfig`): `/auth/otp/**`, `/auth/refresh`, `/auth/google`, swagger, `/_debug/**`; everything else requires a JWT. Sessions are **stateless**; `JwtAuthFilter` validates the `Bearer` token and populates an `AuthPrincipal`. The commented-out password endpoints in `AuthController` indicate password auth is deliberately disabled. (`service/auth/` has the OTP, Google verify, JWT, and session services.)
- **Chat runs on Groq directly.** `ChatService` → `GroqChatClient` (`service/ai`) calls the Groq Chat Completions API (OpenAI-compatible; `groq.*` props; needs `GROQ_API_KEY`) — it does **not** use the external FastAPI for chat. A `HealthDomainGuard` (`service/chat`) enforces health-only: off-topic messages are refused before any LLM call; in-scope messages go to Groq with a health `system_prompt` + a `user_context` (profile + today's `DailyAggregate` metrics). The old `AiChatClient` (FastAPI chat) is left in place but no longer wired.
- **Food-image AI is still proxied.** `AiController`/`AiFoodClient` forward food-image requests to the external FastAPI server (`ai.base-url`, default `:8000`). `/ai/daily-analysis` and `/ai/feedback` are handled **locally** by `AiAnalysisService` (heuristic; feedback persisted to `ai_feedback`). Nutrition analysis (`service/nutrition`) combines the AI prediction with a seeded `FoodItem` catalog (`FoodItemSeeder`) and a confidence threshold.
- **Medication catalog grows from openFDA.** `MedicationController` (`/medications/search`, `/medication-plans`) backs the medication-reminder feature. `MedicationService` merges a local Mongo cache + small Vietnamese baseline seed (`MedicineSeeder`) with live results from the **openFDA** drug-label API (`OpenFdaMedicineClient`, `service/medication`); fetched drugs are cached into the `medicines` collection so the catalog expands over time. openFDA errors/offline fall back silently to cache+seed (never throws).
- **Health data has a raw→aggregate model.** Raw events (`HealthEventRaw`, water/sleep/workout logs) are rolled up into `DailyAggregate` (`DailyAggregateService`) which feeds `SummaryService` and `CalendarService` for the calendar/summary endpoints.
- **Workout tracking is session-based:** start → pause/resume → points/steps → end (`WorkoutTrackingController`), accumulating `WorkoutPoint`s into a `WorkoutSession`.

CORS is **not** configured in `SecurityConfig` — if the FE hits cross-origin issues, that is the place to add it.

## Conventions (both projects)

- Commits follow **Conventional Commits**, enforced by **commitlint + husky**. Use `npm run commit` (commitizen) in either project. The FE additionally runs ESLint + Prettier on staged files via lint-staged pre-commit.
- API responses are commonly wrapped in `{ data: ... }`; the FE strips this with `unwrapApiData()`.
