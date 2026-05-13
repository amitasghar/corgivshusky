# Corgi vs Husky — Game Design Spec

**Date:** 2026-05-13  
**Status:** Approved

---

## Overview

A browser-based two-player artillery game in the spirit of Tank War. One player controls a Corgi, the other a Husky. They take turns lobbing bacon at each other across a randomly generated platform landscape. First to land a direct hit wins. Supports single-player (vs adaptive AI) and two-player (via WebSocket room code).

---

## Tech Stack

| Layer | Technology |
|---|---|
| Game client | Phaser 3 (HTML5, Canvas) |
| Build tool | Vite |
| WebSocket server | Node.js + `ws` library |
| Client hosting | Netlify (free tier, manual deploy) |
| Server hosting | Railway (free tier, always-on) |
| Source control | GitHub (via `gh` CLI) |

**Deploy workflow (no auto-billing):**
1. `npm run build` in `client/` → produces `client/dist/`
2. `netlify deploy --prod --dir client/dist` → pushes client to Netlify
3. `git push` → triggers Railway redeploy of the server

**Environment variables:**
- `VITE_WS_URL` — WebSocket server URL (e.g. `wss://corgivshusky.up.railway.app`)
- `.env.example` committed; actual `.env` gitignored

---

## Architecture

Two processes, cleanly separated:

```
[ Browser: Phaser 3 client ]  <──WebSocket──>  [ Node.js server: ws ]
```

- The **client** owns all rendering, input, animation, and local game logic. It sends player actions to the server and receives authoritative game state back.
- The **server** owns game state: room management, whose turn it is, both dog positions, hit detection, and AI logic. It is the single source of truth.
- **Single-player mode** uses the same client and server — the server's second "player" is the AI running server-side. The client code path is identical whether facing a human or CPU.

---

## Project Structure

```
corgivshusky/
├── client/
│   ├── src/
│   │   ├── main.js              # Phaser game init, scene registry
│   │   ├── scenes/
│   │   │   ├── MenuScene.js     # Main menu, mode select (1P / 2P)
│   │   │   ├── LobbyScene.js    # Room code create/join UI
│   │   │   ├── GameScene.js     # Core game loop, input, rendering
│   │   │   └── GameOverScene.js # Win/loss screen, play again
│   │   ├── game/
│   │   │   ├── physics.js       # Projectile trajectory math
│   │   │   ├── platforms.js     # Platform generation algorithm
│   │   │   └── network.js       # WebSocket client wrapper
│   │   └── assets/
│   │       ├── sprites/         # Pixel art spritesheets (corgi, husky, bacon)
│   │       └── sounds/          # Bark, sizzle, hit SFX
│   ├── index.html
│   ├── vite.config.js
│   ├── .env.example
│   └── package.json
│
├── server/
│   ├── index.js                 # Entry point, ws server, room manager
│   ├── room.js                  # Room state: players, turn, positions, AI
│   ├── physics.js               # Authoritative trajectory math (mirrors client)
│   └── package.json
│
├── .gitignore
└── netlify.toml                 # publish = "client/dist"
```

`physics.js` is duplicated in client and server with identical math. The server is authoritative for hit detection; the client replays the same arc for animation. They stay in sync via the same shared gravity constant and formula.

---

## Game Mechanics

### Terrain & Spawning

- 3–5 floating platforms generated per round, random width (80–200px) and vertical position
- Dogs always spawn on a platform, never mid-air
- Dogs placed on opposite sides: player 1 in the left third, player 2 in the right third
- Minimum horizontal separation enforced at spawn to prevent overlap

### Turn Structure

1. Active player presses left/right arrow keys to nudge angle (1° per press, hold to repeat)
2. An angle indicator arrow is shown on the active dog sprite (arc: 0°–180°, always facing opponent)
3. Player holds spacebar to charge the power bar (fills 0–100% over ~2 seconds), releases to fire
4. Bacon travels as a pixel art sprite along the computed parabolic arc
5. Server resolves hit detection before animation completes; both clients receive the result
6. **Hit:** game over → win/loss screen
7. **Miss (off-screen or hits a platform):** bacon passes through platforms — only a direct dog hit counts. Turn switches to opponent.

### Physics

```
vx = power * cos(angle)
vy = -power * sin(angle)    // negative = upward in canvas coords

each tick:
  x += vx
  y += vy
  vy += gravity             // gravity = 0.15 (named constant, tunable)
```

Gravity is a named constant (`GRAVITY = 0.15`) so changing the game world (Moon, Jupiter, etc.) is a one-line edit. Wind is not included in v1.

### Win Condition

One direct bacon hit eliminates the opponent. No HP bar. Instant, high-stakes rounds.

---

## Multiplayer — WebSocket Protocol

All messages are JSON.

**Client → Server:**

```json
{ "type": "create_room" }
{ "type": "join_room", "code": "BARK-42" }
{ "type": "fire", "angle": 47, "power": 0.68 }
```

**Server → Client:**

```json
{ "type": "room_created", "code": "BARK-42", "player": 1 }
{ "type": "waiting_for_opponent" }
{ "type": "game_start", "platforms": [...], "positions": { "p1": { "x": 120, "y": 340 }, "p2": { "x": 680, "y": 220 } }, "turn": 1 }
{ "type": "fire_result", "angle": 47, "power": 0.68, "hit": false, "turn": 2 }
{ "type": "fire_result", "angle": 47, "power": 0.68, "hit": true, "winner": 1 }
{ "type": "opponent_disconnected" }
{ "type": "error", "message": "Room not found" }
```

Both clients receive `fire_result` so they animate the identical arc simultaneously. The `hit` boolean drives game-over vs turn-flip.

Room codes are word-number pairs generated server-side (e.g. `WOOF-73`, `BARK-12`, `TAIL-55`). The word is chosen from a fixed dog-themed wordlist; the number is a random 2-digit suffix. Each room holds exactly 2 connections.

---

## Single-Player AI

The AI runs server-side in `room.js`. When a room is in single-player mode, the server acts as player 2.

**Targeting:** The AI solves the ballistic formula in reverse given the exact positions of both dogs to find the ideal angle and power.

**Noise (adaptive difficulty):**

```
noise = baseNoise * (decayFactor ^ turnNumber) + minNoise
firedAngle = idealAngle + random(-noise, +noise)
firedPower = idealPower + random(-noise * 0.3, +noise * 0.3)
```

| Parameter | Value | Effect |
|---|---|---|
| `baseNoise` | 25° | Large initial inaccuracy |
| `decayFactor` | 0.82 | ~18% noise reduction per turn |
| `minNoise` | 3° | Never fully accurate — always fallible |

At turn 1 the AI is off by ±25°. By turn 5, ±10°. By turn 8, ±5°. The floor of `minNoise` means a miss is always possible, keeping tension without the AI feeling scripted.

**Turn pacing:** AI "thinks" for 1–2 seconds (randomized delay) before firing to avoid feeling instant and robotic.

---

## Art Direction

- **Style:** Pixel art, 16-bit aesthetic
- **Characters:** Corgi (player 1, warm orange/tan palette) and Husky (player 2, blue/grey palette)
- **Projectile:** Bacon strip with a slight tumbling animation in flight
- **UI:** Retro pixel font, angle arrow indicator on active dog, power bar below active dog
- **Platforms:** Simple colored rectangular blocks with a pixel border

---

## Out of Scope (v1)

- Destructible terrain (v2 candidate)
- Wind (v2 candidate)
- Multiple weapons (v2 candidate)
- Planet gravity modes (v2 candidate — gravity constant is already parameterized)
- Sound effects (nice-to-have, add after core gameplay works)
- Mobile/touch controls
- Accounts, leaderboards, matchmaking
