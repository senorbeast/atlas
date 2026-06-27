# Repository Guidelines

## Project Structure & Module Organization

This workspace contains two main projects:

- `atlas-backend/`: Go multiplayer backend. Source lives under `internal/`, with room orchestration in `internal/game_room`, game rules in `internal/games`, protobuf contracts in `internal/protobufs/assets`, generated Go protobufs in `internal/protobufs`, and WebSocket handlers in `internal/web_socket`.
- `atlas-mutli-game/`: Next.js frontend. App routes live in `app/`, reusable UI and game components in `src/components`, Zustand stores in `src/store`, hooks in `src/hooks`, WebSocket transport in `src/network`, protocol mappings/types in `src/protocol`, and public assets in `public/`.

Architecture notes are in `AI_AGENT_GUIDE.md`, `atlas-backend/FUTURE_GAMES.md`, `atlas-mutli-game/REALTIME_ARCHITECTURE.md`, and `atlas-mutli-game/BACKEND_REQUIREMENTS.md`.

## Build, Test, and Development Commands

Backend:

```powershell
cd atlas-backend
$env:GOCACHE = "D:\Huehue\atlas\.gocache"
go run .
go test ./...
go test -race ./...
```

Frontend:

```powershell
cd atlas-mutli-game
pnpm install
pnpm proto:gen
pnpm dev
pnpm typecheck
pnpm lint
pnpm format:check
pnpm build
```

Run the backend before manually testing rooms, chat, turns, and WebSocket behavior.

## Coding Style & Naming Conventions

Use `gofmt` for Go. Keep backend domain logic separate from protobuf transport mappings where practical. Prefer small exported interfaces/types only where they clarify extension points.

Frontend uses TypeScript, React, Next.js, Zustand, Prettier, and ESLint. Keep WebSocket lifecycle logic transport-focused in `src/network` and hooks; UI should consume hooks/store selectors rather than raw protobuf messages. Use PascalCase for React components, camelCase for functions/variables, and strict typed payloads.

## Testing Guidelines

Backend tests use Go's standard `testing` package and live beside source as `*_test.go`. Cover room snapshots, turn order, scoring, chat pagination, city validation, expiry, and WebSocket event ordering.

Frontend regression tests are planned in `atlas-mutli-game/TESTING.md`; until test dependencies are added, use `typecheck`, `lint`, `format:check`, `build`, and manual two-client verification.

## Commit & Pull Request Guidelines

Recent history uses short imperative commits such as `feat: ...`, `Refactor ...`, and `Update ...`. Prefer concise, scoped messages: `feat: add strict turn snapshots`.

PRs should include a summary, test results, linked issue/context, screenshots or screen recordings for UI changes, and notes for protobuf or contract changes. Do not include Docker-dependent verification unless explicitly requested.

## Agent-Specific Instructions

Preserve existing user changes. Regenerate protobuf artifacts when `.proto` contracts change. Keep future-game work generic: validate move, apply state, update score/metadata, broadcast events, and provide snapshots for late joiners.
