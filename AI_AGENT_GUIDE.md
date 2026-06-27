# Atlas AI Agent Guide

This workspace contains two independent project repositories that together form Atlas:

- `atlas-backend`: Go HTTP/WebSocket backend using binary protobuf messages.
- `atlas-mutli-game`: Next.js, React Three Fiber, Tailwind, Zustand frontend. The directory is spelled `mutli` on disk.

Start with `ARCHITECTURE.md` for diagrams and cross-project flow, then read the project guide for the area you are editing:

- `atlas-backend/AI_AGENT_GUIDE.md`
- `atlas-mutli-game/AI_AGENT_GUIDE.md`

## System Shape

```mermaid
flowchart LR
  FE["atlas-mutli-game<br/>Next.js + R3F"]
  API["Next API proxy<br/>/api/rooms/*"]
  BE["atlas-backend<br/>Go HTTP + WebSocket"]
  Rooms["RoomManager<br/>in-memory rooms"]
  Game["games.Game<br/>atlas-word"]

  FE -- "HTTP create/chat" --> API
  API -- "GET /create<br/>GET /rooms/{id}/chat" --> BE
  FE -- "protobuf WebSocket<br/>/rooms/{id}/ws" --> BE
  BE --> Rooms --> Game
```

The backend is authoritative for room membership, player identity, chat sender identity, accepted cities, turn ownership, scoring, expiry, and snapshots. The frontend owns presentation, local UX validation, globe animation, and state hydration.

## Current Runtime Flow

1. Frontend creates a room through `GET /create?gameKind=atlas-word&turnMode=strict-turns`.
2. Backend returns `{ roomId, gameKind, status, turnMode }`.
3. Frontend opens `ws://localhost:8080/rooms/{roomId}/ws`.
4. First WebSocket frame is protobuf `JOIN_ROOM` with display name, game kind, and turn mode.
5. Backend validates join and sends `SEND_ON_CONNECT_ACK` with player id, room snapshot, player scores, active turn, and game snapshot.
6. Frontend fetches chat history from `/rooms/{roomId}/chat`.
7. Gameplay sends `SEND_GAME_UPDATE`; accepted moves broadcast game update, game state, then room update.

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant BE as Backend
  participant R as Room
  FE->>BE: GET /create
  BE->>R: Create room
  BE-->>FE: room metadata
  FE->>BE: WebSocket /rooms/{id}/ws
  FE->>BE: JOIN_ROOM
  BE->>R: Add player + snapshot
  BE-->>FE: SEND_ON_CONNECT_ACK
  FE->>BE: GET /rooms/{id}/chat
  BE-->>FE: chat page
```

## Project Boundaries

Backend responsibilities:

- Room lifecycle, cleanup, expiry, and membership.
- Player metadata, connection state, turns, and score updates.
- Chat validation, in-memory history, and pagination.
- Protobuf WebSocket encode/decode and broadcast ordering.
- Generic game interface and Atlas-specific validation.

Frontend responsibilities:

- App routes, game HUD, lobby, chat panel, and globe rendering.
- Stable WebSocket lifecycle through `useAtlasRealtime`.
- Store hydration from ACKs, room updates, game snapshots, and chat history.
- Local advisory validation for city existence, duplicate cities, and turn gating.
- TypeScript protobuf generation and domain mapping.

## Agent Workflow

Before editing:

1. Check both project repositories with `git status --short`.
2. Read the relevant project guide and `ARCHITECTURE.md`.
3. Identify whether the change is backend-only, frontend-only, or protocol-spanning.
4. For protocol changes, update `.proto` definitions first, regenerate backend and frontend artifacts, then update both senders and receivers.

## Commands

Backend:

```powershell
cd atlas-backend
$env:GOCACHE = "D:\Huehue\atlas\.gocache"
go run .
go test ./...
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

## Documentation Conventions

Keep architecture docs current when changing flow:

- Root `ARCHITECTURE.md`: cross-project diagrams, contracts, runtime flow.
- Backend guide: package boundaries, room/game lifecycle, protobuf/WebSocket behavior.
- Frontend guide: route/component/store/network structure and UI hydration.
- `atlas-backend/FUTURE_GAMES.md`: future game extension model.
- `atlas-mutli-game/BACKEND_REQUIREMENTS.md`: frontend-facing backend contract.

If a feature is planned but not implemented, label it clearly.
