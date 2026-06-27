# Atlas Architecture

Atlas is split into two repositories inside this workspace:

- `atlas-backend`: Go HTTP/WebSocket service that owns rooms, players, chat, turns, scores, and authoritative Atlas city validation.
- `atlas-mutli-game`: Next.js/R3F frontend that owns the lobby, game UI, globe animation, local UX validation, and protobuf WebSocket client.

## System Context

```mermaid
flowchart LR
  Browser["Next.js Client<br/>atlas-mutli-game"]
  NextApi["Next API Proxy<br/>/api/*"]
  Backend["Go Backend<br/>atlas-backend"]
  RoomManager["RoomManager<br/>in-memory rooms"]
  Game["Game Interface<br/>atlas-word"]

  Browser -- "HTTP create/chat" --> NextApi
  NextApi -- "HTTP /create<br/>/rooms/{id}/chat" --> Backend
  Browser -- "Binary protobuf WebSocket<br/>/rooms/{id}/ws" --> Backend
  Backend --> RoomManager
  RoomManager --> Game
```

The backend is authoritative. The frontend may reject obviously invalid input for fast feedback, but room state, player identity, accepted cities, turn ownership, scores, and chat identity come from backend ACKs, updates, and snapshots.

## Runtime Join Flow

```mermaid
sequenceDiagram
  participant UI as Frontend UI
  participant Client as atlasClient
  participant BE as Backend
  participant Room as RoomManager

  UI->>BE: GET /create?gameKind=atlas-word&turnMode=strict-turns
  BE->>Room: Create room
  BE-->>UI: { roomId, gameKind, status, turnMode }
  UI->>Client: connect(roomId, displayName)
  Client->>BE: GET /rooms/{roomId}/ws
  BE-->>Client: WebSocket upgraded
  Client->>BE: JOIN_ROOM protobuf
  BE->>Room: Validate name, room, game kind, turn mode
  Room-->>BE: Player + room/game snapshot
  BE-->>Client: SEND_ON_CONNECT_ACK
  Client->>BE: GET /rooms/{roomId}/chat?limit=50
  BE-->>Client: Latest chat page
  Client-->>UI: Hydrate store
```

## Accepted Move Flow

```mermaid
sequenceDiagram
  participant A as Active Player
  participant Client as atlasClient
  participant BE as Backend
  participant Room as GameRoom
  participant Game as AtlasWordGame
  participant Others as Room Clients

  A->>Client: Submit city
  Client->>BE: SEND_GAME_UPDATE submit_city
  BE->>Room: ApplyPlayerAction
  Room->>Room: Check strict-turn ownership
  Room->>Game: Validate and apply city
  Game-->>Room: Accepted update + game snapshot
  Room->>Room: Increment score and advance turn
  BE-->>Others: BROADCAST_GAME_UPDATE
  BE-->>Others: RESPOND_GAME_STATE
  BE-->>Others: BROADCAST_ROOM_UPDATE
```

Rejected moves emit `SEND_ERROR` and do not mutate city history, score, turn, or room metadata.

## Backend Module Shape

```mermaid
flowchart TD
  Main["main.go<br/>routes and server"]
  WS["internal/web_socket<br/>upgrade, join, dispatch"]
  Manager["internal/game_room<br/>RoomManager and GameRoom"]
  Chat["chat.go<br/>history and pagination"]
  Turns["turns.go<br/>strict/free-for-all policy"]
  Scoring["scoring.go<br/>score policy"]
  Games["internal/games<br/>Game interface"]
  Atlas["AtlasWordGame<br/>city validation/history"]
  Proto["internal/protobufs<br/>generated transport types"]

  Main --> WS
  Main --> Manager
  WS --> Manager
  WS --> Proto
  Manager --> Chat
  Manager --> Turns
  Manager --> Scoring
  Manager --> Games
  Games --> Atlas
  Manager --> Proto
```

`RoomManager` orchestrates lifecycle and lookup. `GameRoom` owns one room’s state. Game-specific validation stays behind the `games.Game` interface so future games can reuse rooms, chat, player metadata, turn modes, scoring, expiry, and snapshot delivery.

## Frontend Module Shape

```mermaid
flowchart TD
  Routes["app routes<br/>/, /game, /try"]
  UI["src/components/dom<br/>lobby, game HUD, chat"]
  Canvas["src/components/canvas<br/>globe and arcs"]
  Hooks["src/hooks<br/>useAtlasRealtime/useAtlasWordGame"]
  Store["src/store<br/>Zustand slices"]
  Client["src/network/atlasClient.ts<br/>WebSocket/protobuf transport"]
  Protocol["src/protocol<br/>generated + domain types"]
  Data["src/data/cities.ts<br/>local city lookup"]

  Routes --> UI
  Routes --> Canvas
  UI --> Hooks
  UI --> Store
  Hooks --> Client
  Hooks --> Store
  Client --> Protocol
  Client --> Store
  Hooks --> Data
```

Components should consume hooks and store selectors. Raw WebSocket and protobuf handling belongs in `atlasClient` and protocol mapping code, not UI components.

## Late Join Contract

```mermaid
flowchart LR
  Ack["SEND_ON_CONNECT_ACK"]
  Room["Room snapshot<br/>status, turn mode, players, scores"]
  Game["Game snapshot<br/>accepted cities, current letter, active turn"]
  Chat["HTTP chat page<br/>latest-first, paginated"]
  UI["Hydrated frontend state"]

  Ack --> Room --> UI
  Ack --> Game --> UI
  Chat --> UI
```

New players can join an existing game because the ACK contains enough room and game state to render the current turn, scores, and accepted city history. Chat is fetched separately to keep ACK payloads bounded.

## Protocol Rules

- WebSocket frames are binary protobuf messages.
- The first WebSocket message from the browser must be `JOIN_ROOM`.
- Stored chat messages are room-scoped and do not include `roomId`.
- Accepted move event ordering is `BROADCAST_GAME_UPDATE`, then `RESPOND_GAME_STATE`, then `BROADCAST_ROOM_UPDATE`.
- `.proto` files are the cross-project contract; regenerate Go and TypeScript artifacts after contract edits.

## Extension Path For New Games

```mermaid
flowchart TD
  Kind["Choose gameKind"]
  Proto["Add action/snapshot protocol fields"]
  Game["Implement games.Game"]
  Validate["Move validation"]
  Score["Score policy"]
  Turn["Turn policy needs"]
  Snapshot["Snapshot/history mapping"]
  UI["Frontend hook and UI"]
  Tests["Backend + frontend regression tests"]

  Kind --> Proto --> Game
  Game --> Validate --> Score --> Turn --> Snapshot --> UI --> Tests
```

For most games in this family, the reusable loop is: check turn, validate move, mutate game state, update score/metadata, broadcast accepted event, broadcast full game snapshot, broadcast room/player snapshot.
