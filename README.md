<div align="center">

<img src="fitlog-ui/public/icon-192.png" width="88" alt="FitLog logo" />

# FitLog

**A full-stack fitness tracker for workouts, nutrition and body progress**

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

**Live:** [emirkoroglu.online](https://www.emirkoroglu.online) · [Türkçe](README.tr.md)

<img src="docs/screenshots/landing.png" alt="FitLog landing page" width="900" />

</div>

## Overview

FitLog brings workout programs, live workout logging, nutrition, water and supplement tracking, body measurements and goals into one application.

- **Backend:** ASP.NET Core 9 Web API, structured with Clean Architecture (Domain, Application, Infrastructure, API).
- **Frontend:** React and TypeScript, installable as a PWA, light and dark themes, Turkish and English UI.
- **Hosting:** API on Render (Docker), database on Neon (PostgreSQL), frontend on Vercel.

## Features

**Training**
- Muscle map: a body heat map showing weekly sets per muscle group for the selected program.
- 16 ready-made program templates (Push/Pull/Legs, Full Body, Upper/Lower) or fully custom programs.
- Drag-and-drop exercise ordering and supersets.
- Library of 190+ exercises with typo-tolerant search and how-to notes.
- Live workout mode with set logging, rest timer, plate calculator, warm-up sets and RPE.
- Progression suggestions based on the previous session.
- Cardio logging with calorie estimates.

**Nutrition**
- Database of 160+ Turkish and international foods with typo-tolerant search.
- Barcode scanning with product data from Open Food Facts.
- Meal templates and one-click copy of a previous day.
- Calorie and macro targets with progress bars, and suggestions based on what is left for the day.
- Daily supplement checklist.

**Tracking and analysis**
- Per-exercise charts for estimated 1RM, heaviest set and volume; weekly volume and personal records.
- Workout calendar and streaks.
- Body measurements, estimated body fat and progress photos.
- BMI, BMR and 1RM calculators.
- AI coach that gives suggestions from the user's own data (OpenAI API).

**Platform**
- 26 achievement badges and goal tracking.
- Onboarding tour for new users and update notifications.
- Admin panel with user statistics, account locking and password reset.

## Screenshots

| Dashboard | Programs and muscle map |
|:---:|:---:|
| <img src="docs/screenshots/dashboard.png" alt="Dashboard" /> | <img src="docs/screenshots/workouts-muscle-map.png" alt="Programs and muscle map" /> |
| **Live workout mode** | **Progress** |
| <img src="docs/screenshots/workout-mode.png" alt="Live workout mode" /> | <img src="docs/screenshots/progress.png" alt="Progress charts" /> |
| **Nutrition** | **Calendar** |
| <img src="docs/screenshots/nutrition.png" alt="Nutrition tracking" /> | <img src="docs/screenshots/calendar.png" alt="Workout calendar" /> |

## Tech stack

| Area | Technologies |
|---|---|
| Backend | .NET 9, ASP.NET Core Web API, Entity Framework Core 9 (Npgsql), ASP.NET Identity, JWT with refresh tokens, FluentValidation, Swagger |
| Frontend | React 19, TypeScript 5.9, Vite 7, React Router 7, Chart.js, ZXing (barcode), PWA |
| Integrations | OpenAI API (AI coach), Resend (password reset email), Open Food Facts |
| Infrastructure | Docker, Render, Neon (PostgreSQL), Vercel |

## Architecture

```
FitLog.API             Controllers, middleware, authentication
FitLog.Application     DTOs, service interfaces, validators
FitLog.Infrastructure  DbContext, migrations, services, Identity, OpenAI, email
FitLog.Domain          Entities
fitlog-ui              React + TypeScript client (Vite)
```

## Getting started

**Requirements:** .NET 9 SDK, Node.js 20+, PostgreSQL 14+ (local or Docker)

```bash
git clone https://github.com/EmirKoroglu3/FitLog.git
cd FitLog

# Database
docker run -d --name fitlog-pg -p 5432:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=fitlog postgres:16-alpine

# Backend: set the connection string and a JWT secret (32+ characters) in the copied file
cp FitLog.API/appsettings.Development.json.example FitLog.API/appsettings.Development.json
dotnet restore
dotnet ef database update --project FitLog.Infrastructure --startup-project FitLog.API
dotnet run --project FitLog.API --launch-profile http

# Frontend
cd fitlog-ui
cp .env.example .env
npm install
npm run dev
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:5001 |
| Swagger UI | http://localhost:5001/swagger |

Production setup (Render, Neon, Vercel) is described in [DEPLOY.md](DEPLOY.md).

## API overview

All endpoints are under `/api`; full details are in Swagger.

| Area | Endpoints |
|---|---|
| Auth | `auth/register`, `auth/login`, `auth/refresh`, `auth/forgot-password`, `auth/reset-password` |
| Programs | `workout/programs`, `workout/days`, `workout/exercises` |
| Sessions | `sessions`, `sessions/exercise-history`, `sessions/weekly-volume`, `sessions/personal-records` |
| Nutrition | `nutrition`, `nutrition/summary`, `meal-templates`, `foods/custom` |
| Body | `body/measurements`, `body/water/{date}`, `body/photos` |
| Goals | `goals`, `goals/one-rep-max` |
| AI coach | `aicoach/analyze` |
| Admin | `admin/stats`, `admin/users`, `admin/users/{id}/lock` |

## License

MIT. See [LICENSE](LICENSE).

## Author

**Emir Köroğlu** · [GitHub](https://github.com/EmirKoroglu3) · [LinkedIn](https://www.linkedin.com/in/emir-koroglu/) · [Portfolio](https://emirkoroglu.com)
