# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 実行環境 (Execution Environment)

このプロジェクトは **Windows PowerShell 5.1** で動作しています。コマンド実行時は必ず以下を守ること:

- パスは Windows 形式を使う: `C:\Users\user\...` （`/c/Users/...` のような bash 形式は不可）
- `&&` や `||` でコマンドを連結しない。1コマンドずつ実行する
- bash コマンドを使わない（例: `tail` → `Select-Object -Last N`、`cat` → `Get-Content`、`head` → `Select-Object -First N`）
- リダイレクトは PowerShell 構文に合わせる（`2>$null` など）
- `cd` でディレクトリを変更したあとのコマンドは別の PowerShell 呼び出しで実行する

## Stack

- **Backend:** Express 5 + TypeScript + TypeORM + PostgreSQL 16, running on Node 20
- **Frontend:** Angular 21 standalone components + Vitest, served separately
- **Infrastructure:** Backend + DB in Docker Compose; frontend runs locally outside Docker

## Dev Environment Startup

```bash
# 1. Start backend API (port 3000) and PostgreSQL (host port 5433)
docker-compose up

# 2. In a separate terminal, start the Angular dev server (port 4200)
cd frontend && npm start
```

The frontend is not containerized — it must be started manually alongside Docker.

## Required Backend Environment

Create `backend/.env` (not committed):

```
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=postgres
DB_DATABASE=muscle_tracker
JWT_SECRET=<change-this>
```

When running inside Docker, `DB_HOST` should be the service name (`db`), not `localhost`.

## Code Style

- **Indentation:** 2 spaces
- **Quotes:** Single quotes in TypeScript (`singleQuote: true`)
- **Line length:** 100 characters (Prettier `printWidth: 100`)
- **TypeScript:** Strict mode enabled in both backend and frontend
- **Frontend tests:** Vitest with jsdom — not Jest or Jasmine

## Angular Patterns

- Use **standalone components** — no NgModules in this project
- State management uses Angular **signals**, not RxJS subjects
- No `environment.ts` files — the API base URL is hardcoded to `http://localhost:3000` in each component file. When adding new HTTP calls or refactoring, keep this in mind and update all affected files if the URL changes.

## Architecture Notes

- **TypeORM `synchronize: true`** — the database schema is auto-synced from entities on startup; no migration files are needed in development
- **Seed data** — `MuscleGroupService` and `ExerciseService` automatically seed master data on every startup
- **Auth:** JWT Bearer tokens; the `authMiddleware` validates all protected routes

## Branch Conventions

Use `feature/`, `fix/`, or `chore/` prefixes (e.g., `feature/add-exercise-history`).
