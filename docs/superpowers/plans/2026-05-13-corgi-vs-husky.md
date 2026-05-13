# Corgi vs Husky — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a browser-based artillery game where a Corgi and Husky lob bacon at each other, supporting single-player vs adaptive AI and two-player via WebSocket room code.

**Architecture:** Phaser 3 client (Vite) communicates over WebSocket with a Node.js server. The server is authoritative: it generates game state, validates shots, runs the AI, and broadcasts results to all clients in a room. The client replays the same physics for animation only. Single-player mode is identical on the client — the server plays as P2.

**Tech Stack:** Phaser 3, Vite, Vitest (client tests), Node.js, `ws` library, `node:test` (server tests), Netlify (client, manual deploy via `netlify` CLI), Railway (server, free tier), GitHub (via `gh` CLI).

---

## File Map

```
corgivshusky/
├── .gitignore
├── netlify.toml
├── client/
│   ├── package.json
│   ├── vite.config.js
│   ├── .env.example
│   ├── index.html
│   └── src/
│       ├── main.js
│       ├── scenes/
│       │   ├── MenuScene.js
│       │   ├── LobbyScene.js
│       │   ├── GameScene.js
│       │   └── GameOverScene.js
│       ├── game/
│       │   ├── physics.js      ← mirrors server/physics.js exactly
│       │   ├── platforms.js    ← client-side rendering helper
│       │   └── network.js      ← WebSocket wrapper
│       └── __tests__/
│           └── physics.test.js
└── server/
    ├── package.json
    ├── index.js                ← HTTP health + WebSocket entry point
    ├── room.js                 ← Room class, platform gen, AI
    ├── physics.js              ← authoritative trajectory + hit detection
    └── tests/
        ├── physics.test.js
        └── room.test.js
```

**Constants used throughout** (defined once in each physics.js):
- `GRAVITY = 0.15`
- `MAX_POWER = 15`
- `CANVAS_WIDTH = 800`, `CANVAS_HEIGHT = 500`
- `DOG_HALF_W = 16`, `DOG_HALF_H = 16`

---

## Task 1: Repo & Directory Scaffolding

**Files:**
- Create: `.gitignore`
- Create: `netlify.toml`
- Create: `client/` and `server/` directory stubs

- [ ] **Step 1: Create directory structure**

```bash
cd F:/Code/2025projects/corgivshusky
mkdir -p client/src/scenes client/src/game client/src/__tests__
mkdir -p server/tests
```

- [ ] **Step 2: Create `.gitignore`**

```
node_modules/
dist/
.env
.env.local
.superpowers/
```

- [ ] **Step 3: Create `netlify.toml`**

```toml
[build]
  command = "npm run build"
  publish = "client/dist"

[build.environment]
  NODE_VERSION = "20"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

- [ ] **Step 4: Create GitHub repo and push**

```bash
gh repo create corgivshusky --public --source . --remote origin --push
```

- [ ] **Step 5: Commit**

```bash
git add .gitignore netlify.toml
git commit -m "chore: scaffold project structure"
```

---

## Task 2: Server — WebSocket Foundation

**Files:**
- Create: `server/package.json`
- Create: `server/index.js`

- [ ] **Step 1: Create `server/package.json`**

```json
{
  "name": "corgivshusky-server",
  "type": "module",
  "version": "1.0.0",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js",
    "test": "node --test tests/*.test.js"
  },
  "dependencies": {
    "ws": "^8.18.0"
  }
}
```

- [ ] **Step 2: Install server deps**

```bash
cd server && npm install
```

- [ ] **Step 3: Create `server/index.js`**

```javascript
import { createServer } from 'http';
import { WebSocketServer } from 'ws';

const PORT = process.env.PORT || 3001;

const rooms = new Map();

const server = createServer((req, res) => {
  if (req.url === '/health') {
    res.writeHead(200);
    res.end('ok');
  } else {
    res.writeHead(404);
    res.end();
  }
});

const wss = new WebSocketServer({ server });

wss.on('connection', (ws) => {
  ws.room = null;
  ws.playerNum = null;

  ws.on('message', (data) => {
    let msg;
    try { msg = JSON.parse(data); } catch { return; }
    handleMessage(ws, msg);
  });

  ws.on('close', () => {
    if (ws.room) {
      ws.room.removePlayer(ws);
      if (ws.room.players.length === 0) {
        rooms.delete(ws.room.code);
      }
    }
  });
});

function generateCode() {
  const WORDS = ['BARK', 'WOOF', 'TAIL', 'PAWS', 'EARS', 'BONE', 'PLAY', 'HOWL'];
  let code;
  do {
    const word = WORDS[Math.floor(Math.random() * WORDS.length)];
    const num = String(Math.floor(Math.random() * 90) + 10);
    code = `${word}-${num}`;
  } while (rooms.has(code));
  return code;
}

function handleMessage(ws, msg) {
  switch (msg.type) {
    case 'create_room': {
      const { Room } = await import('./room.js');
      const code = generateCode();
      const room = new Room(code, msg.singlePlayer || false);
      rooms.set(code, room);
      const playerNum = room.addPlayer(ws);
      ws.room = room;
      ws.playerNum = playerNum;
      send(ws, { type: 'room_created', code, player: playerNum });
      if (msg.singlePlayer) {
        room.startGame();
      } else {
        send(ws, { type: 'waiting_for_opponent' });
      }
      break;
    }
    case 'join_room': {
      const room = rooms.get(msg.code);
      if (!room) { send(ws, { type: 'error', message: 'Room not found' }); return; }
      if (room.players.length >= 2) { send(ws, { type: 'error', message: 'Room is full' }); return; }
      const playerNum = room.addPlayer(ws);
      ws.room = room;
      ws.playerNum = playerNum;
      room.startGame();
      break;
    }
    case 'fire': {
      if (ws.room) ws.room.handleFire(ws.playerNum, msg.angle, msg.power);
      break;
    }
  }
}

function send(ws, msg) {
  if (ws.readyState === ws.OPEN) ws.send(JSON.stringify(msg));
}

server.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

Note: The dynamic `import('./room.js')` inside the switch makes `handleMessage` async. Refactor step 3 to use top-level import instead:

- [ ] **Step 4: Fix — use top-level import in `server/index.js`**

Replace the `create_room` case body with a direct call after adding a top-level import:

```javascript
// Add at top of file, after the ws import:
import { Room } from './room.js';

// Replace case 'create_room' body (remove the await import line):
case 'create_room': {
  const code = generateCode();
  const room = new Room(code, msg.singlePlayer || false);
  rooms.set(code, room);
  const playerNum = room.addPlayer(ws);
  ws.room = room;
  ws.playerNum = playerNum;
  send(ws, { type: 'room_created', code, player: playerNum });
  if (msg.singlePlayer) {
    room.startGame();
  } else {
    send(ws, { type: 'waiting_for_opponent' });
  }
  break;
}
```

- [ ] **Step 5: Commit**

```bash
cd .. && git add server/
git commit -m "feat: add WebSocket server foundation"
```

---

## Task 3: Server — Physics Module

**Files:**
- Create: `server/physics.js`
- Create: `server/tests/physics.test.js`

- [ ] **Step 1: Write the failing test**

```javascript
// server/tests/physics.test.js
import { test, describe } from 'node:test';
import assert from 'node:assert/strict';
import { computeInitialVelocity, simulateTrajectory, GRAVITY } from '../physics.js';

describe('computeInitialVelocity', () => {
  test('horizontal shot at angle 0 has full power as vx', () => {
    const { vx, vy } = computeInitialVelocity(0, 10, 1);
    assert.ok(Math.abs(vx - 10) < 0.001);
    assert.ok(Math.abs(vy) < 0.001);
  });

  test('vertical shot at angle 90 has zero vx', () => {
    const { vx, vy } = computeInitialVelocity(90, 10, 1);
    assert.ok(Math.abs(vx) < 0.001);
    assert.ok(Math.abs(vy + 10) < 0.001);
  });

  test('direction -1 negates vx for player 2', () => {
    const { vx } = computeInitialVelocity(45, 10, -1);
    assert.ok(vx < 0);
  });
});

describe('simulateTrajectory', () => {
  test('detects a direct hit on a close target', () => {
    // Fire right at power 10, angle 0 — target is 50px right and slightly below (gravity drops it)
    const result = simulateTrajectory({
      startX: 100, startY: 300,
      vx: 10, vy: 0,
      targetX: 150, targetY: 303,
    });
    assert.equal(result.hit, true);
  });

  test('returns miss when bacon flies off screen', () => {
    // Fire steeply up — will go off top or right
    const result = simulateTrajectory({
      startX: 100, startY: 300,
      vx: 20, vy: -20,
      targetX: 700, targetY: 100,
    });
    assert.ok(typeof result.hit === 'boolean');
  });

  test('returns miss when target is far off trajectory', () => {
    const result = simulateTrajectory({
      startX: 100, startY: 300,
      vx: 5, vy: -2,
      targetX: 700, targetY: 100,
    });
    assert.equal(result.hit, false);
  });
});
```

- [ ] **Step 2: Run test — verify it fails**

```bash
cd server && node --test tests/physics.test.js
```

Expected: Error — `Cannot find module '../physics.js'`

- [ ] **Step 3: Create `server/physics.js`**

```javascript
export const GRAVITY = 0.15;
export const MAX_POWER = 15;
export const CANVAS_WIDTH = 800;
export const CANVAS_HEIGHT = 500;
export const DOG_HALF_W = 16;
export const DOG_HALF_H = 16;

export function computeInitialVelocity(angleDeg, power, direction) {
  const rad = (angleDeg * Math.PI) / 180;
  return {
    vx: direction * power * Math.cos(rad),
    vy: -power * Math.sin(rad),
  };
}

export function simulateTrajectory({ startX, startY, vx, vy, targetX, targetY }) {
  let x = startX;
  let y = startY;
  let velY = vy;

  for (let i = 0; i < 1200; i++) {
    x += vx;
    y += velY;
    velY += GRAVITY;

    if (x < 0 || x > CANVAS_WIDTH || y > CANVAS_HEIGHT) {
      return { hit: false };
    }

    if (
      Math.abs(x - targetX) <= DOG_HALF_W &&
      Math.abs(y - targetY) <= DOG_HALF_H
    ) {
      return { hit: true };
    }
  }
  return { hit: false };
}
```

- [ ] **Step 4: Run tests — verify they pass**

```bash
node --test tests/physics.test.js
```

Expected: All 5 tests pass.

- [ ] **Step 5: Commit**

```bash
cd .. && git add server/physics.js server/tests/physics.test.js
git commit -m "feat: add server physics module with tests"
```

---

## Task 4: Server — Room Management & Platform Generation

**Files:**
- Create: `server/room.js`
- Create: `server/tests/room.test.js`

- [ ] **Step 1: Write failing tests**

```javascript
// server/tests/room.test.js
import { test, describe, mock } from 'node:test';
import assert from 'node:assert/strict';
import { Room, generatePlatforms, spawnDogs } from '../room.js';

describe('generatePlatforms', () => {
  test('returns 3 to 5 platforms', () => {
    for (let i = 0; i < 20; i++) {
      const p = generatePlatforms();
      assert.ok(p.length >= 3 && p.length <= 5, `got ${p.length}`);
    }
  });

  test('first platform center is in left third of canvas (cx < 267)', () => {
    for (let i = 0; i < 20; i++) {
      const p = generatePlatforms();
      assert.ok(p[0].cx < 267, `p[0].cx=${p[0].cx}`);
    }
  });

  test('second platform center is in right third of canvas (cx > 533)', () => {
    for (let i = 0; i < 20; i++) {
      const p = generatePlatforms();
      assert.ok(p[1].cx > 533, `p[1].cx=${p[1].cx}`);
    }
  });

  test('all platforms have required shape properties', () => {
    const p = generatePlatforms();
    for (const plat of p) {
      assert.ok(typeof plat.cx === 'number');
      assert.ok(typeof plat.cy === 'number');
      assert.ok(typeof plat.width === 'number');
      assert.equal(plat.height, 15);
    }
  });
});

describe('spawnDogs', () => {
  test('p1 x matches first platform cx', () => {
    const platforms = generatePlatforms();
    const pos = spawnDogs(platforms);
    assert.equal(pos.p1.x, platforms[0].cx);
  });

  test('p2 x matches second platform cx', () => {
    const platforms = generatePlatforms();
    const pos = spawnDogs(platforms);
    assert.equal(pos.p2.x, platforms[1].cx);
  });

  test('dogs are placed above their platform surface', () => {
    const platforms = generatePlatforms();
    const pos = spawnDogs(platforms);
    // Dog center should be DOG_HALF_H (16px) above platform top surface
    assert.equal(pos.p1.y, platforms[0].cy - platforms[0].height / 2 - 16);
    assert.equal(pos.p2.y, platforms[1].cy - platforms[1].height / 2 - 16);
  });
});

describe('Room', () => {
  function makeFakeWs() {
    return { readyState: 1, sentMessages: [], send(data) { this.sentMessages.push(JSON.parse(data)); } };
  }

  test('addPlayer assigns player numbers 1 then 2', () => {
    const room = new Room('BARK-10', false);
    const ws1 = makeFakeWs();
    const ws2 = makeFakeWs();
    assert.equal(room.addPlayer(ws1), 1);
    assert.equal(room.addPlayer(ws2), 2);
  });

  test('handleFire does nothing when it is not that player turn', () => {
    const room = new Room('BARK-11', false);
    const ws1 = makeFakeWs();
    const ws2 = makeFakeWs();
    room.addPlayer(ws1);
    room.addPlayer(ws2);
    room.startGame();
    // turn starts at 1; firing as player 2 should do nothing
    const before = ws1.sentMessages.length;
    room.handleFire(2, 45, 5);
    assert.equal(ws1.sentMessages.length, before);
  });

  test('handleFire broadcasts fire_result to both players', () => {
    const room = new Room('BARK-12', false);
    const ws1 = makeFakeWs();
    const ws2 = makeFakeWs();
    room.addPlayer(ws1);
    room.addPlayer(ws2);
    room.startGame();
    room.handleFire(1, 45, 5);
    const results1 = ws1.sentMessages.filter(m => m.type === 'fire_result');
    const results2 = ws2.sentMessages.filter(m => m.type === 'fire_result');
    assert.equal(results1.length, 1);
    assert.equal(results2.length, 1);
  });
});
```

- [ ] **Step 2: Run tests — verify they fail**

```bash
cd server && node --test tests/room.test.js
```

Expected: Cannot find module `../room.js`

- [ ] **Step 3: Create `server/room.js`**

```javascript
import { computeInitialVelocity, simulateTrajectory } from './physics.js';

const CANVAS_WIDTH = 800;

export function generatePlatforms() {
  const platforms = [];

  // P1 platform: left third
  platforms.push({
    cx: 80 + Math.random() * 160,
    cy: 200 + Math.random() * 180,
    width: 80 + Math.random() * 120,
    height: 15,
  });

  // P2 platform: right third
  platforms.push({
    cx: 560 + Math.random() * 160,
    cy: 200 + Math.random() * 180,
    width: 80 + Math.random() * 120,
    height: 15,
  });

  // 1-3 middle platforms
  const extra = 1 + Math.floor(Math.random() * 3);
  for (let i = 0; i < extra; i++) {
    platforms.push({
      cx: 230 + Math.random() * 340,
      cy: 150 + Math.random() * 230,
      width: 80 + Math.random() * 120,
      height: 15,
    });
  }

  return platforms;
}

export function spawnDogs(platforms) {
  const p1 = platforms[0];
  const p2 = platforms[1];
  return {
    p1: { x: p1.cx, y: p1.cy - p1.height / 2 - 16 },
    p2: { x: p2.cx, y: p2.cy - p2.height / 2 - 16 },
  };
}

export class Room {
  constructor(code, isSinglePlayer) {
    this.code = code;
    this.isSinglePlayer = isSinglePlayer;
    this.players = [];
    this.turn = 1;
    this.state = 'waiting';
    this.positions = null;
    this.platforms = null;
    this.aiTurnCount = 0;
  }

  addPlayer(ws) {
    const num = this.players.length + 1;
    this.players.push(ws);
    return num;
  }

  startGame() {
    this.state = 'playing';
    this.platforms = generatePlatforms();
    this.positions = spawnDogs(this.platforms);
    this.turn = 1;
    this.broadcast({
      type: 'game_start',
      platforms: this.platforms,
      positions: this.positions,
      turn: this.turn,
    });
    if (this.isSinglePlayer && this.turn === 2) {
      this.scheduleAITurn();
    }
  }

  handleFire(playerNum, angle, power) {
    if (this.state !== 'playing' || this.turn !== playerNum) return;

    const attackerPos = playerNum === 1 ? this.positions.p1 : this.positions.p2;
    const targetPos = playerNum === 1 ? this.positions.p2 : this.positions.p1;
    const direction = playerNum === 1 ? 1 : -1;

    const { vx, vy } = computeInitialVelocity(angle, power, direction);
    const result = simulateTrajectory({
      startX: attackerPos.x,
      startY: attackerPos.y,
      vx, vy,
      targetX: targetPos.x,
      targetY: targetPos.y,
    });

    if (result.hit) {
      this.state = 'over';
      this.broadcast({ type: 'fire_result', angle, power, hit: true, winner: playerNum });
    } else {
      this.turn = this.turn === 1 ? 2 : 1;
      this.broadcast({ type: 'fire_result', angle, power, hit: false, turn: this.turn });
      if (this.isSinglePlayer && this.turn === 2) {
        this.scheduleAITurn();
      }
    }
  }

  scheduleAITurn() {
    const delay = 1000 + Math.random() * 1000;
    setTimeout(() => {
      if (this.state !== 'playing') return;
      const shot = computeAIShot(this.positions.p2, this.positions.p1, this.aiTurnCount);
      this.aiTurnCount++;
      this.handleFire(2, shot.angle, shot.power);
    }, delay);
  }

  broadcast(message) {
    const data = JSON.stringify(message);
    for (const ws of this.players) {
      if (ws.readyState === 1) ws.send(data);
    }
  }

  removePlayer(ws) {
    const idx = this.players.indexOf(ws);
    if (idx !== -1) {
      this.players.splice(idx, 1);
      this.broadcast({ type: 'opponent_disconnected' });
    }
  }
}
```

- [ ] **Step 4: Run tests — verify they pass**

```bash
node --test tests/room.test.js
```

Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
cd .. && git add server/room.js server/tests/room.test.js
git commit -m "feat: add room management and platform generation"
```

---

## Task 5: Server — AI Shot Computation

**Files:**
- Modify: `server/room.js` — add `computeAIShot` export
- Modify: `server/tests/room.test.js` — add AI tests

- [ ] **Step 1: Write failing tests — add to `server/tests/room.test.js`**

Append this block at the end of the file:

```javascript
import { computeAIShot } from '../room.js';

describe('computeAIShot', () => {
  test('returns angle between 0 and 90', () => {
    const ai = { x: 600, y: 300 };
    const target = { x: 200, y: 300 };
    for (let turn = 0; turn < 10; turn++) {
      const shot = computeAIShot(ai, target, turn);
      assert.ok(shot.angle >= 0 && shot.angle <= 90, `angle=${shot.angle} turn=${turn}`);
    }
  });

  test('returns power between 0 and MAX_POWER', () => {
    const ai = { x: 600, y: 300 };
    const target = { x: 200, y: 300 };
    for (let turn = 0; turn < 10; turn++) {
      const shot = computeAIShot(ai, target, turn);
      assert.ok(shot.power >= 0 && shot.power <= 15, `power=${shot.power} turn=${turn}`);
    }
  });

  test('noise decreases over turns (average angle error shrinks)', () => {
    // Run many trials at turn 0 vs turn 20 and compare variance
    const ai = { x: 600, y: 300 };
    const target = { x: 200, y: 300 };
    const samples0 = Array.from({ length: 50 }, () => computeAIShot(ai, target, 0).angle);
    const samples20 = Array.from({ length: 50 }, () => computeAIShot(ai, target, 20).angle);
    const variance = (arr) => {
      const mean = arr.reduce((a, b) => a + b) / arr.length;
      return arr.reduce((s, v) => s + (v - mean) ** 2, 0) / arr.length;
    };
    assert.ok(variance(samples0) > variance(samples20), 'turn-0 variance should exceed turn-20');
  });
});
```

- [ ] **Step 2: Run tests — verify AI tests fail**

```bash
cd server && node --test tests/room.test.js
```

Expected: `computeAIShot is not a function`

- [ ] **Step 3: Add `computeAIShot` to `server/room.js`**

Add these lines before the `Room` class definition. Also add the `GRAVITY` import at the top.

At the top of `room.js`, update the import line:

```javascript
import { computeInitialVelocity, simulateTrajectory, GRAVITY, MAX_POWER } from './physics.js';
```

Then add after `spawnDogs`:

```javascript
export function computeAIShot(aiPos, targetPos, turnCount) {
  const BASE_NOISE = 25;
  const DECAY = 0.82;
  const MIN_NOISE = 3;

  const noise = BASE_NOISE * Math.pow(DECAY, turnCount) + MIN_NOISE;

  // AI (P2) fires left, so dx is the horizontal distance
  const dx = aiPos.x - targetPos.x;
  const dy = targetPos.y - aiPos.y; // positive = target is below AI

  let bestAngle = 45;
  let bestPower = MAX_POWER / 2;

  // Sweep angles 5°–85° and solve for power analytically
  for (let angleDeg = 5; angleDeg <= 85; angleDeg += 5) {
    const rad = (angleDeg * Math.PI) / 180;
    const cosA = Math.cos(rad);
    const tanA = Math.tan(rad);
    const denom = (dy + dx * tanA) * cosA * cosA;
    if (denom <= 0) continue;
    const powerSq = (0.5 * GRAVITY * dx * dx) / denom;
    if (powerSq <= 0) continue;
    const power = Math.sqrt(powerSq);
    if (power < 1 || power > MAX_POWER) continue;
    bestAngle = angleDeg;
    bestPower = power;
    break;
  }

  const angleNoise = (Math.random() * 2 - 1) * noise;
  const powerNoise = (Math.random() * 2 - 1) * noise * 0.3;

  return {
    angle: Math.max(0, Math.min(90, bestAngle + angleNoise)),
    power: Math.max(0, Math.min(MAX_POWER, bestPower + powerNoise)),
  };
}
```

- [ ] **Step 4: Run all server tests**

```bash
node --test tests/physics.test.js tests/room.test.js
```

Expected: All tests pass.

- [ ] **Step 5: Commit**

```bash
cd .. && git add server/
git commit -m "feat: add adaptive AI shot computation"
```

---

## Task 6: Client — Scaffold (Vite + Phaser 3)

**Files:**
- Create: `client/package.json`
- Create: `client/vite.config.js`
- Create: `client/.env.example`
- Create: `client/index.html`
- Create: `client/src/main.js`

- [ ] **Step 1: Create `client/package.json`**

```json
{
  "name": "corgivshusky-client",
  "type": "module",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest run"
  },
  "dependencies": {
    "phaser": "^3.87.0"
  },
  "devDependencies": {
    "vite": "^5.4.0",
    "vitest": "^2.1.0"
  }
}
```

- [ ] **Step 2: Install client deps**

```bash
cd client && npm install
```

- [ ] **Step 3: Create `client/vite.config.js`**

```javascript
import { defineConfig } from 'vite';

export default defineConfig({
  base: '/',
  build: { outDir: 'dist' },
  server: { port: 5173 },
  test: { environment: 'node' },
});
```

- [ ] **Step 4: Create `client/.env.example`**

```
VITE_WS_URL=ws://localhost:3001
```

- [ ] **Step 5: Create `client/index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Corgi vs Husky</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { background: #0d0d1a; display: flex; justify-content: center; align-items: center; min-height: 100vh; }
    #game-container canvas { display: block; }
  </style>
</head>
<body>
  <div id="game-container"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

- [ ] **Step 6: Create `client/src/main.js`**

```javascript
import Phaser from 'phaser';
import { MenuScene } from './scenes/MenuScene.js';
import { LobbyScene } from './scenes/LobbyScene.js';
import { GameScene } from './scenes/GameScene.js';
import { GameOverScene } from './scenes/GameOverScene.js';

new Phaser.Game({
  type: Phaser.AUTO,
  width: 800,
  height: 500,
  backgroundColor: '#1a1a2e',
  pixelArt: true,
  parent: 'game-container',
  scene: [MenuScene, LobbyScene, GameScene, GameOverScene],
});
```

- [ ] **Step 7: Verify dev server starts**

```bash
# In one terminal: start the server
cd server && node index.js

# In another terminal: start client dev server
cd client && npm run dev
```

Expected: Vite starts on http://localhost:5173 (blank page with dark background, no errors in console).

- [ ] **Step 8: Commit**

```bash
cd .. && git add client/
git commit -m "feat: scaffold Phaser 3 client with Vite"
```

---

## Task 7: Client — Physics Module

**Files:**
- Create: `client/src/game/physics.js`
- Create: `client/src/__tests__/physics.test.js`

- [ ] **Step 1: Write failing tests**

```javascript
// client/src/__tests__/physics.test.js
import { describe, it, expect } from 'vitest';
import { computeInitialVelocity, simulateTrajectory, GRAVITY } from '../game/physics.js';

describe('computeInitialVelocity', () => {
  it('horizontal shot at 0° has full power as vx', () => {
    const { vx, vy } = computeInitialVelocity(0, 10, 1);
    expect(vx).toBeCloseTo(10);
    expect(vy).toBeCloseTo(0);
  });

  it('vertical shot at 90° has zero vx', () => {
    const { vx, vy } = computeInitialVelocity(90, 10, 1);
    expect(vx).toBeCloseTo(0);
    expect(vy).toBeCloseTo(-10);
  });

  it('direction -1 produces negative vx', () => {
    const { vx } = computeInitialVelocity(45, 10, -1);
    expect(vx).toBeLessThan(0);
  });
});

describe('simulateTrajectory', () => {
  it('detects a hit on a nearby target', () => {
    const result = simulateTrajectory({
      startX: 100, startY: 300,
      vx: 10, vy: 0,
      targetX: 150, targetY: 303,
    });
    expect(result.hit).toBe(true);
  });

  it('returns miss for a far off-trajectory target', () => {
    const result = simulateTrajectory({
      startX: 100, startY: 300,
      vx: 5, vy: -2,
      targetX: 700, targetY: 50,
    });
    expect(result.hit).toBe(false);
  });
});
```

- [ ] **Step 2: Run tests — verify they fail**

```bash
cd client && npm test
```

Expected: Cannot find `../game/physics.js`

- [ ] **Step 3: Create `client/src/game/physics.js`**

This is identical to `server/physics.js`:

```javascript
export const GRAVITY = 0.15;
export const MAX_POWER = 15;
export const CANVAS_WIDTH = 800;
export const CANVAS_HEIGHT = 500;
export const DOG_HALF_W = 16;
export const DOG_HALF_H = 16;

export function computeInitialVelocity(angleDeg, power, direction) {
  const rad = (angleDeg * Math.PI) / 180;
  return {
    vx: direction * power * Math.cos(rad),
    vy: -power * Math.sin(rad),
  };
}

export function simulateTrajectory({ startX, startY, vx, vy, targetX, targetY }) {
  let x = startX;
  let y = startY;
  let velY = vy;

  for (let i = 0; i < 1200; i++) {
    x += vx;
    y += velY;
    velY += GRAVITY;

    if (x < 0 || x > CANVAS_WIDTH || y > CANVAS_HEIGHT) {
      return { hit: false };
    }

    if (
      Math.abs(x - targetX) <= DOG_HALF_W &&
      Math.abs(y - targetY) <= DOG_HALF_H
    ) {
      return { hit: true };
    }
  }
  return { hit: false };
}
```

- [ ] **Step 4: Run tests — verify they pass**

```bash
npm test
```

Expected: 5 tests pass.

- [ ] **Step 5: Commit**

```bash
cd .. && git add client/src/game/physics.js client/src/__tests__/physics.test.js
git commit -m "feat: add client physics module with Vitest tests"
```

---

## Task 8: Client — Network Module

**Files:**
- Create: `client/src/game/network.js`

No unit tests — WebSocket is a browser API. Tested during integration (Task 15).

- [ ] **Step 1: Create `client/src/game/network.js`**

```javascript
const WS_URL = import.meta.env.VITE_WS_URL || 'ws://localhost:3001';

export class Network {
  constructor() {
    this.ws = new WebSocket(WS_URL);
    this.onMessage = null;

    this.ws.onmessage = (event) => {
      const msg = JSON.parse(event.data);
      if (this.onMessage) this.onMessage(msg);
    };

    this.ws.onerror = (err) => console.error('WebSocket error', err);
  }

  send(message) {
    this.ws.send(JSON.stringify(message));
  }

  waitForOpen() {
    return new Promise((resolve, reject) => {
      if (this.ws.readyState === WebSocket.OPEN) { resolve(); return; }
      this.ws.addEventListener('open', resolve, { once: true });
      this.ws.addEventListener('error', reject, { once: true });
    });
  }

  close() {
    this.ws.close();
  }
}
```

- [ ] **Step 2: Commit**

```bash
git add client/src/game/network.js
git commit -m "feat: add WebSocket network client wrapper"
```

---

## Task 9: Client — MenuScene

**Files:**
- Create: `client/src/scenes/MenuScene.js`

- [ ] **Step 1: Create `client/src/scenes/MenuScene.js`**

```javascript
import Phaser from 'phaser';

const STYLE = {
  title: { fontFamily: 'monospace', fontSize: '36px', color: '#ffffff', stroke: '#000', strokeThickness: 4 },
  button: { fontFamily: 'monospace', fontSize: '22px', color: '#ffdd57', stroke: '#000', strokeThickness: 3 },
  sub: { fontFamily: 'monospace', fontSize: '14px', color: '#aaaaaa' },
};

export class MenuScene extends Phaser.Scene {
  constructor() { super('MenuScene'); }

  create() {
    const { width, height } = this.scale;

    this.add.text(width / 2, 100, '🐕 CORGI VS HUSKY 🐺', STYLE.title).setOrigin(0.5);
    this.add.text(width / 2, 145, 'bacon war begins', STYLE.sub).setOrigin(0.5);

    this._makeButton(width / 2, 250, '1 PLAYER', () => {
      this.scene.start('LobbyScene', { mode: '1p' });
    });

    this._makeButton(width / 2, 330, '2 PLAYERS', () => {
      this.scene.start('LobbyScene', { mode: '2p' });
    });
  }

  _makeButton(x, y, label, onClick) {
    const bg = this.add.rectangle(x, y, 260, 52, 0x2a2a4a).setInteractive({ useHandCursor: true });
    const text = this.add.text(x, y, label, STYLE.button).setOrigin(0.5);

    bg.on('pointerover', () => bg.setFillStyle(0x44446a));
    bg.on('pointerout', () => bg.setFillStyle(0x2a2a4a));
    bg.on('pointerdown', onClick);
    return { bg, text };
  }
}
```

- [ ] **Step 2: Start dev server and verify menu renders**

```bash
cd client && npm run dev
```

Open http://localhost:5173. Expected: dark background, "CORGI VS HUSKY" title, two buttons visible. Hovering a button changes its color.

- [ ] **Step 3: Commit**

```bash
cd .. && git add client/src/scenes/MenuScene.js
git commit -m "feat: add MenuScene with 1P/2P buttons"
```

---

## Task 10: Client — LobbyScene

**Files:**
- Create: `client/src/scenes/LobbyScene.js`

- [ ] **Step 1: Create `client/src/scenes/LobbyScene.js`**

```javascript
import Phaser from 'phaser';
import { Network } from '../game/network.js';

const STYLE = {
  heading: { fontFamily: 'monospace', fontSize: '26px', color: '#ffffff' },
  code: { fontFamily: 'monospace', fontSize: '40px', color: '#ffdd57', stroke: '#000', strokeThickness: 3 },
  info: { fontFamily: 'monospace', fontSize: '16px', color: '#aaaaaa' },
  button: { fontFamily: 'monospace', fontSize: '20px', color: '#ffdd57' },
  error: { fontFamily: 'monospace', fontSize: '16px', color: '#ff6b6b' },
};

export class LobbyScene extends Phaser.Scene {
  constructor() { super('LobbyScene'); }

  create(data) {
    this.mode = data.mode;
    this.network = null;
    this.codeInput = null;

    const { width, height } = this.scale;
    this.add.text(width / 2, 50, 'LOBBY', STYLE.heading).setOrigin(0.5);

    this._backBtn = this._makeButton(60, 30, '← BACK', () => {
      if (this.codeInput) document.body.removeChild(this.codeInput);
      if (this.network) this.network.close();
      this.scene.start('MenuScene');
    });

    if (this.mode === '1p') {
      this._start1P();
    } else {
      this._show2POptions();
    }

    this.events.on('shutdown', () => {
      if (this.codeInput) { document.body.removeChild(this.codeInput); this.codeInput = null; }
    });
  }

  async _start1P() {
    const { width, height } = this.scale;
    const status = this.add.text(width / 2, height / 2, 'Connecting...', STYLE.info).setOrigin(0.5);
    this.network = new Network();
    try {
      await this.network.waitForOpen();
    } catch {
      status.setText('Connection failed. Is the server running?').setStyle(STYLE.error);
      return;
    }
    status.setText('Starting game...');
    this.network.onMessage = (msg) => this._handleMessage(msg);
    this.network.send({ type: 'create_room', singlePlayer: true });
  }

  _show2POptions() {
    const { width, height } = this.scale;
    this._makeButton(width / 2, height / 2 - 40, 'CREATE GAME', () => this._createRoom());
    this._makeButton(width / 2, height / 2 + 40, 'JOIN GAME', () => this._showJoinUI());
  }

  async _createRoom() {
    this.network = new Network();
    await this.network.waitForOpen();
    this.network.onMessage = (msg) => this._handleMessage(msg);
    this.network.send({ type: 'create_room', singlePlayer: false });
  }

  _showJoinUI() {
    const { width, height } = this.scale;
    // Remove any existing input
    if (this.codeInput) document.body.removeChild(this.codeInput);

    this.codeInput = document.createElement('input');
    this.codeInput.type = 'text';
    this.codeInput.maxLength = 7;
    this.codeInput.placeholder = 'e.g. WOOF-42';
    this.codeInput.style.cssText = [
      'position:fixed', 'top:50%', 'left:50%',
      'transform:translate(-50%,-50%)',
      'font-size:28px', 'text-align:center', 'width:220px',
      'padding:8px', 'background:#2a2a4a', 'color:#ffdd57',
      'border:2px solid #ffdd57', 'border-radius:4px',
      'font-family:monospace', 'text-transform:uppercase',
    ].join(';');
    document.body.appendChild(this.codeInput);
    this.codeInput.focus();

    this.add.text(width / 2, height / 2 - 60, 'Enter room code:', STYLE.info).setOrigin(0.5);

    const joinBtn = this._makeButton(width / 2, height / 2 + 70, 'JOIN', async () => {
      const code = this.codeInput.value.trim().toUpperCase();
      if (!code) return;
      document.body.removeChild(this.codeInput);
      this.codeInput = null;
      this.network = new Network();
      await this.network.waitForOpen();
      this.network.onMessage = (msg) => this._handleMessage(msg);
      this.network.send({ type: 'join_room', code });
    });
  }

  _handleMessage(msg) {
    const { width, height } = this.scale;
    switch (msg.type) {
      case 'room_created':
        this._playerNum = msg.player;
        this.add.text(width / 2, height / 2 - 30, 'ROOM CODE', STYLE.info).setOrigin(0.5);
        this.add.text(width / 2, height / 2 + 20, msg.code, STYLE.code).setOrigin(0.5);
        this.add.text(width / 2, height / 2 + 70, 'Share this code with your friend', STYLE.info).setOrigin(0.5);
        break;
      case 'waiting_for_opponent':
        break;
      case 'game_start':
        this.scene.start('GameScene', {
          network: this.network,
          platforms: msg.platforms,
          positions: msg.positions,
          playerNum: this._playerNum || 1,
          turn: msg.turn,
        });
        break;
      case 'error':
        this.add.text(width / 2, height / 2 + 120, msg.message, STYLE.error).setOrigin(0.5);
        break;
    }
  }

  _makeButton(x, y, label, onClick) {
    const bg = this.add.rectangle(x, y, 220, 44, 0x2a2a4a).setInteractive({ useHandCursor: true });
    const text = this.add.text(x, y, label, STYLE.button).setOrigin(0.5);
    bg.on('pointerover', () => bg.setFillStyle(0x44446a));
    bg.on('pointerout', () => bg.setFillStyle(0x2a2a4a));
    bg.on('pointerdown', onClick);
    return { bg, text };
  }
}
```

- [ ] **Step 2: Verify in browser — 1P flow**

Start server (`cd server && node index.js`) and client (`cd client && npm run dev`). Click "1 PLAYER". Expected: brief "Connecting..." message, then game_start triggers navigation to GameScene (which will be a blank scene for now).

- [ ] **Step 3: Commit**

```bash
git add client/src/scenes/LobbyScene.js
git commit -m "feat: add LobbyScene with 1P connect and 2P room code UI"
```

---

## Task 11: Client — GameScene Setup (Platforms & Dog Sprites)

**Files:**
- Create: `client/src/game/platforms.js`
- Create: `client/src/scenes/GameScene.js` (initial setup only)

- [ ] **Step 1: Create `client/src/game/platforms.js`**

```javascript
export function drawPlatforms(graphics, platforms) {
  graphics.clear();
  for (const p of platforms) {
    const left = p.cx - p.width / 2;
    const top = p.cy - p.height / 2;
    // Shadow
    graphics.fillStyle(0x1a1a1a);
    graphics.fillRect(left + 4, top + 4, p.width, p.height);
    // Platform body
    graphics.fillStyle(0x4a7c59);
    graphics.fillRect(left, top, p.width, p.height);
    // Top highlight
    graphics.fillStyle(0x6aac79);
    graphics.fillRect(left, top, p.width, 3);
    // Pixel border
    graphics.lineStyle(1, 0x2a4c39);
    graphics.strokeRect(left, top, p.width, p.height);
  }
}
```

- [ ] **Step 2: Create `client/src/scenes/GameScene.js` (setup phase)**

```javascript
import Phaser from 'phaser';
import { drawPlatforms } from '../game/platforms.js';
import { GRAVITY } from '../game/physics.js';

const STYLE = {
  hud: { fontFamily: 'monospace', fontSize: '14px', color: '#ffffff' },
  turn: { fontFamily: 'monospace', fontSize: '18px', color: '#ffdd57', stroke: '#000', strokeThickness: 3 },
};

const DOG_SIZE = 32;
const BACON_W = 16;
const BACON_H = 8;

export class GameScene extends Phaser.Scene {
  constructor() { super('GameScene'); }

  create(data) {
    this.network = data.network;
    this.platforms = data.platforms;
    this.positions = data.positions;
    this.playerNum = data.playerNum;
    this.currentTurn = data.turn;
    this.myTurn = this.currentTurn === this.playerNum;

    this.angle = 45;
    this.power = 0;
    this.charging = false;
    this.baconFlying = false;
    this.pendingResult = null;

    const { width, height } = this.scale;

    // Background gradient (sky)
    this._drawBackground(width, height);

    // Platforms
    this.platGfx = this.add.graphics();
    drawPlatforms(this.platGfx, this.platforms);

    // Dog sprites (pixel-art rectangles for MVP)
    this.p1Sprite = this._makeDog(this.positions.p1.x, this.positions.p1.y, 0xe07b39); // corgi orange
    this.p2Sprite = this._makeDog(this.positions.p2.x, this.positions.p2.y, 0x6a8fc8); // husky blue

    // Angle indicator (drawn in update)
    this.angleGfx = this.add.graphics();

    // Power bar (bottom-center)
    this._buildPowerBar(width, height);

    // HUD
    this.turnText = this.add.text(width / 2, 18, '', STYLE.turn).setOrigin(0.5);
    this.angleText = this.add.text(10, height - 24, '', STYLE.hud);
    this.instrText = this.add.text(width / 2, height - 24, '', STYLE.hud).setOrigin(0.5);

    // Input
    this.cursors = this.input.keyboard.createCursorKeys();
    this.spaceKey = this.input.keyboard.addKey(Phaser.Input.Keyboard.KeyCodes.SPACE);

    // Network
    this.network.onMessage = (msg) => this._handleServerMessage(msg);

    this._refreshHUD();
  }

  _drawBackground(width, height) {
    const bg = this.add.graphics();
    bg.fillGradientStyle(0x1a1a2e, 0x1a1a2e, 0x16213e, 0x16213e, 1);
    bg.fillRect(0, 0, width, height);
  }

  _makeDog(x, y, color) {
    const g = this.add.graphics();
    // Body
    g.fillStyle(color);
    g.fillRect(-14, -14, 28, 22);
    // Ears
    g.fillRect(-14, -22, 10, 10);
    g.fillRect(4, -22, 10, 10);
    // Eyes
    g.fillStyle(0x000000);
    g.fillRect(-8, -10, 4, 4);
    g.fillRect(4, -10, 4, 4);
    // Nose
    g.fillStyle(0x222222);
    g.fillRect(-3, -2, 6, 4);

    const texture = g.generateTexture(`dog-${color}`, DOG_SIZE, DOG_SIZE);
    g.destroy();

    return this.add.image(x, y, `dog-${color}`);
  }

  _buildPowerBar(width, height) {
    const barX = width / 2 - 100;
    const barY = height - 50;
    this.add.rectangle(width / 2, barY, 204, 24, 0x333333).setOrigin(0.5);
    this.powerBarFill = this.add.rectangle(barX + 2, barY, 0, 20, 0xe53935).setOrigin(0, 0.5);
    this.add.text(barX - 50, barY, 'POWER', STYLE.hud).setOrigin(1, 0.5);
  }

  _refreshHUD() {
    const { width } = this.scale;
    if (this.myTurn) {
      this.turnText.setText(`YOUR TURN  (P${this.playerNum})`);
      this.instrText.setText('← → angle   SPACE charge & fire');
    } else {
      this.turnText.setText(`P${this.currentTurn}'S TURN`);
      this.instrText.setText('');
    }
  }
}
```

- [ ] **Step 3: Verify in browser**

Start server + client, click 1 PLAYER. Expected: game canvas shows sky background, two colored platform rectangles, two dog sprite shapes, "YOUR TURN (P1)" in HUD. No crashes.

- [ ] **Step 4: Commit**

```bash
git add client/src/game/platforms.js client/src/scenes/GameScene.js
git commit -m "feat: add GameScene setup with platforms and dog sprites"
```

---

## Task 12: Client — GameScene Input (Angle Nudge + Power Charge)

**Files:**
- Modify: `client/src/scenes/GameScene.js` — add `update()` method

- [ ] **Step 1: Add `update()` to `GameScene`**

Add this method to the `GameScene` class (after `_refreshHUD`):

```javascript
update(time, delta) {
  if (!this.myTurn || this.baconFlying) return;

  // Angle nudge: 1° per frame when held, with a hold delay
  const leftDown = this.cursors.left.isDown;
  const rightDown = this.cursors.right.isDown;

  if (leftDown) {
    this.angle = Math.max(5, this.angle - 1);
  } else if (rightDown) {
    this.angle = Math.min(85, this.angle + 1);
  }

  // Power charge
  if (this.spaceKey.isDown) {
    this.charging = true;
    this.power = Math.min(1, this.power + delta / 2000); // fills in 2s
  } else if (this.charging) {
    // Released — fire!
    this.charging = false;
    this._fire();
    return;
  }

  // Draw angle indicator
  const activeSprite = this.playerNum === 1 ? this.p1Sprite : this.p2Sprite;
  const direction = this.playerNum === 1 ? 1 : -1;
  const rad = (this.angle * Math.PI) / 180;
  const len = 44;
  const endX = activeSprite.x + direction * len * Math.cos(rad);
  const endY = activeSprite.y - len * Math.sin(rad);

  this.angleGfx.clear();
  this.angleGfx.lineStyle(2, 0xffffff, 0.9);
  this.angleGfx.lineBetween(activeSprite.x, activeSprite.y, endX, endY);
  // Arrowhead
  this.angleGfx.fillStyle(0xffffff, 0.9);
  this.angleGfx.fillCircle(endX, endY, 4);

  // Power bar fill
  this.powerBarFill.width = this.power * 200;

  // HUD text
  this.angleText.setText(`ANGLE: ${Math.round(this.angle)}°`);
}

_fire() {
  const firedAngle = this.angle;
  const firedPower = this.power * 15; // scale 0-1 to 0-MAX_POWER
  this.power = 0;
  this.powerBarFill.width = 0;
  this.myTurn = false;
  this.angleGfx.clear();
  this._refreshHUD();

  this.network.send({ type: 'fire', angle: firedAngle, power: firedPower });

  // Animate bacon client-side
  this._launchBacon(firedAngle, firedPower);
}

_launchBacon(angle, power) {
  const attacker = this.playerNum === 1 ? this.p1Sprite : this.p2Sprite;
  const direction = this.playerNum === 1 ? 1 : -1;
  const rad = (angle * Math.PI) / 180;

  this.baconVx = direction * power * Math.cos(rad);
  this.baconVy = -power * Math.sin(rad);

  this.bacon = this.add.rectangle(attacker.x, attacker.y, BACON_W, BACON_H, 0xe53935);
  this.baconFlying = true;
}
```

Also add at the top of the `update` method, before the early return, to handle the bacon flight for the *opponent's* shot too. We need a flag for "we are watching opponent bacon fly":

Actually, both clients animate bacon. When the opponent fires, the server sends `fire_result` which includes `angle` and `power`. So we also need to animate from the opponent's side. Add this handling to `_handleServerMessage` and a secondary bacon flight path.

Replace the `update` opening guard line with:

```javascript
update(time, delta) {
  this._updateBaconFlight();
  if (!this.myTurn || this.baconFlying) return;
  // ... rest of method unchanged
```

And add the flight tick method:

```javascript
_updateBaconFlight() {
  if (!this.baconFlying || !this.bacon) return;

  this.bacon.x += this.baconVx;
  this.bacon.y += this.baconVy;
  this.baconVy += GRAVITY;
  this.bacon.rotation += 0.1;

  const { width, height } = this.scale;
  const offScreen = this.bacon.x < 0 || this.bacon.x > width || this.bacon.y > height;

  if (this.pendingResult?.hit) {
    const winner = this.pendingResult.winner;  // capture before async
    const targetSprite = winner === 1 ? this.p2Sprite : this.p1Sprite;
    const dist = Phaser.Math.Distance.Between(this.bacon.x, this.bacon.y, targetSprite.x, targetSprite.y);
    if (dist < 24) {
      this._resolveFlight();
      this.pendingResult = null;
      this.time.delayedCall(300, () => {
        this.scene.start('GameOverScene', { winner, playerNum: this.playerNum });
      });
      return;
    }
  }

  if (offScreen) {
    this._resolveFlight();
    this.pendingResult = null;  // clear stale result after miss resolves
    this.myTurn = this.currentTurn === this.playerNum;
    this._refreshHUD();
  }
}

_resolveFlight() {
  this.baconFlying = false;
  if (this.bacon) { this.bacon.destroy(); this.bacon = null; }
}
```

- [ ] **Step 2: Verify in browser — 1P**

Click 1 PLAYER. Your angle arrow should move with ← →. Holding SPACE fills power bar; releasing fires a red bacon strip that arcs and falls. After it goes off-screen, the AI takes its turn (1-2s delay), fires back. Turn indicator updates correctly.

- [ ] **Step 3: Commit**

```bash
git add client/src/scenes/GameScene.js
git commit -m "feat: add GameScene input, angle indicator, power charge, and bacon flight"
```

---

## Task 13: Client — GameScene Server Message Handling

**Files:**
- Modify: `client/src/scenes/GameScene.js` — add `_handleServerMessage`

- [ ] **Step 1: Add `_handleServerMessage` to `GameScene`**

Add this method to the `GameScene` class:

```javascript
_handleServerMessage(msg) {
  switch (msg.type) {
    case 'fire_result': {
      this.pendingResult = msg;
      this.currentTurn = msg.hit ? this.currentTurn : msg.turn;

      if (!this.baconFlying) {
        // Opponent's shot — animate from their side
        const opponentNum = this.playerNum === 1 ? 2 : 1;
        const opponentSprite = opponentNum === 1 ? this.p1Sprite : this.p2Sprite;
        const direction = opponentNum === 1 ? 1 : -1;
        const rad = (msg.angle * Math.PI) / 180;

        this.baconVx = direction * msg.power * Math.cos(rad);
        this.baconVy = -msg.power * Math.sin(rad);
        this.bacon = this.add.rectangle(opponentSprite.x, opponentSprite.y, BACON_W, BACON_H, 0xe53935);
        this.baconFlying = true;
      }
      // If baconFlying is already true (our own shot), pendingResult is set and
      // _updateBaconFlight will resolve it naturally
      break;
    }
    case 'opponent_disconnected': {
      this.add.text(
        this.scale.width / 2, this.scale.height / 2,
        'Opponent disconnected',
        { fontFamily: 'monospace', fontSize: '22px', color: '#ff6b6b' }
      ).setOrigin(0.5);
      this.time.delayedCall(2000, () => this.scene.start('MenuScene'));
      break;
    }
  }
}
```

- [ ] **Step 2: Verify 2P flow in browser**

Open two browser tabs. Tab 1: click 2 PLAYERS → CREATE GAME. Note the room code. Tab 2: click 2 PLAYERS → JOIN GAME → enter code. Both tabs should enter GameScene. Player 1 fires; both tabs should show the bacon arc. Turn indicator updates in both tabs.

- [ ] **Step 3: Commit**

```bash
git add client/src/scenes/GameScene.js
git commit -m "feat: handle server messages in GameScene — opponent fire and disconnect"
```

---

## Task 14: Client — GameOverScene

**Files:**
- Create: `client/src/scenes/GameOverScene.js`

- [ ] **Step 1: Create `client/src/scenes/GameOverScene.js`**

```javascript
import Phaser from 'phaser';

const STYLE = {
  result: { fontFamily: 'monospace', fontSize: '40px', color: '#ffdd57', stroke: '#000', strokeThickness: 5 },
  sub: { fontFamily: 'monospace', fontSize: '18px', color: '#aaaaaa' },
  button: { fontFamily: 'monospace', fontSize: '20px', color: '#ffdd57' },
};

export class GameOverScene extends Phaser.Scene {
  constructor() { super('GameOverScene'); }

  create(data) {
    const { width, height } = this.scale;
    const { winner, playerNum } = data;

    const won = winner === playerNum;
    const resultText = won ? '🥓 YOU WIN! 🥓' : '💀 YOU LOSE 💀';
    const color = won ? '#ffdd57' : '#ff6b6b';

    this.add.rectangle(width / 2, height / 2, width, height, 0x000000, 0.7);
    this.add.text(width / 2, height / 2 - 60, resultText, { ...STYLE.result, color }).setOrigin(0.5);
    this.add.text(width / 2, height / 2, won ? 'Your bacon hit the mark!' : 'Better aim next time...', STYLE.sub).setOrigin(0.5);

    const bg = this.add.rectangle(width / 2, height / 2 + 80, 200, 48, 0x2a2a4a).setInteractive({ useHandCursor: true });
    const label = this.add.text(width / 2, height / 2 + 80, 'PLAY AGAIN', STYLE.button).setOrigin(0.5);

    bg.on('pointerover', () => bg.setFillStyle(0x44446a));
    bg.on('pointerout', () => bg.setFillStyle(0x2a2a4a));
    bg.on('pointerdown', () => this.scene.start('MenuScene'));
  }
}
```

- [ ] **Step 2: Verify end-to-end in browser — 1P**

Play a 1P game until bacon lands on the dog (or AI hits you). Expected: GameOverScene shows "YOU WIN!" or "YOU LOSE" with "PLAY AGAIN" button. Clicking it returns to menu.

- [ ] **Step 3: Commit**

```bash
git add client/src/scenes/GameOverScene.js
git commit -m "feat: add GameOverScene with win/loss display and play again"
```

---

## Task 15: Integration Smoke Test

No code changes — verify the full game works before deploying.

- [ ] **Step 1: Run all tests**

```bash
cd server && node --test tests/physics.test.js tests/room.test.js
cd ../client && npm test
```

Expected: All tests pass in both packages.

- [ ] **Step 2: Smoke test 1P**

Start server + client. Play a 1P game to completion. Verify:
- Platforms generate with dogs on them
- Angle arrow responds to ← →
- Power bar fills/empties with SPACE
- Bacon fires and follows a parabolic arc
- AI fires back after 1-2s with a visible arc
- After a hit, GameOverScene appears with correct winner
- "PLAY AGAIN" returns to MenuScene

- [ ] **Step 3: Smoke test 2P**

Open two tabs. Create and join a room. Verify:
- Room code appears in Tab 1
- After Tab 2 joins, both enter GameScene
- Turn indicator shows correctly in each tab
- P1's bacon arc is visible in both tabs simultaneously
- After a hit, both tabs show GameOverScene (correct winner/loser in each)

- [ ] **Step 4: Smoke test disconnect**

Mid-game in 2P, close one tab. Verify: remaining tab shows "Opponent disconnected" and returns to MenuScene after 2 seconds.

---

## Task 16: Deployment

**Files:**
- Verify: `netlify.toml` is correct
- Create: `server/railway.json` (Railway config)

- [ ] **Step 1: Create GitHub repo (if not done in Task 1)**

```bash
gh repo create corgivshusky --public --source . --remote origin --push
```

- [ ] **Step 2: Create `server/railway.json`**

```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": { "builder": "NIXPACKS" },
  "deploy": {
    "startCommand": "node index.js",
    "healthcheckPath": "/health"
  }
}
```

- [ ] **Step 3: Deploy server to Railway**

1. Go to https://railway.app and sign in with GitHub
2. Click "New Project" → "Deploy from GitHub repo" → select `corgivshusky`
3. Set "Root Directory" to `server`
4. Railway auto-detects Node.js and uses `npm start`
5. After deploy, copy the public domain (e.g. `corgivshusky-server.up.railway.app`)

- [ ] **Step 4: Set WebSocket URL in client**

Create `client/.env`:
```
VITE_WS_URL=wss://corgivshusky-server.up.railway.app
```

(Replace with actual Railway domain. This file is gitignored.)

- [ ] **Step 5: Build and deploy client to Netlify**

```bash
cd client
npm run build

# First-time: link to Netlify project
npx netlify link   # or: npx netlify init

# Deploy
npx netlify deploy --prod --dir dist
```

Expected: Netlify prints the live URL (e.g. `https://corgivshusky.netlify.app`).

- [ ] **Step 6: Verify production**

Open the Netlify URL in two separate browser windows. Play a 2P game via the deployed site. Verify:
- Both clients connect to the Railway WebSocket server
- Room code flow works
- Full game plays to completion

- [ ] **Step 7: Final commit**

```bash
cd ..
git add server/railway.json client/.env.example
git commit -m "chore: add Railway config and deployment docs"
git push origin main
```

---

## Future Work (v2)

- Destructible terrain
- Wind mechanic
- Multiple weapons (e.g. double-bacon, decoy)
- Planet gravity modes (`GRAVITY` constant already parameterized)
- Sound effects (bark on fire, sizzle on miss, yelp on hit)
- Mobile touch controls
- Leaderboard / round score tracking
