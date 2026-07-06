# Interpreter Training Simulator

An AI-powered mobile app that trains interpreters using multilingual three-party conversations between a Dutch speaker, a foreign language speaker, and the user acting as interpreter.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)
- Mobile: Expo (React Native) with expo-router

## Where things live

- `artifacts/mobile/` — Expo mobile app
  - `app/(tabs)/` — 4 main tabs: Home, Train, Scenarios, Progress
  - `app/feedback.tsx` — Post-session AI feedback & radar chart
  - `app/monologue.tsx` — Monologue & memory training module
  - `contexts/AppContext.tsx` — App state + AsyncStorage persistence
  - `data/scenarios.ts` — 10 training scenarios (Medical, Legal, Business, Immigration, Police, Education)
  - `data/conversations.ts` — Scripted conversation scripts per scenario
  - `components/` — ChatBubble, ScenarioCard, StatsCard, RadarChart, DifficultyBadge, TypingIndicator
  - `constants/colors.ts` — Light + dark mode design tokens

## Architecture decisions

- Frontend-only on first build: sessions stored in AsyncStorage via AppContext
- Turn-based simulation: scripted conversation scripts drive the 3-party interface
- Modal-based simulation: simulation UI uses React Native Modal to cover tab bar
- SVG radar chart: custom react-native-svg implementation for performance analytics
- Scoring: keyword overlap + time-based fluency calculation (local, no AI backend needed)

## Product

- Dashboard: streak tracker, session stats, quick-start shortcuts, recent history
- Training Simulator: 3-party chat interface (Dutch left, Foreign right, Interpreter bottom)
- Scenario Library: 10 scenarios across 6 domains with difficulty/duration/language filters
- Progress: radar chart (accuracy, fluency, completeness, terminology, speed), badges, session history
- Feedback: per-session score breakdown, error analysis, terminology corrections, improvement tips
- Monologue Training: listen → hide transcript → reproduce → AI score with omission analysis

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Expo workflow uses HMR — only restart for dependency changes, not code changes
- AsyncStorage key: `@interpreter_app_state`
- Simulation params are passed via router.push params to feedback screen

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
