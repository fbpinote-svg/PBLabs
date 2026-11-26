# PBLabs

> **About this repository:** this is a copy of [fitri-hy/PBLabs](https://github.com/fitri-hy/PBLabs) (MIT) used by our team for testing.
> It adds configurable ports and public host names (see [Local setup on Windows](#local-setup-on-windows-this-repository)).
> Game assets are **not** included: they are not covered by the MIT license, so every developer gets them separately.

<img src="./public/1.png" />

An unofficial, open-source web version of Point Blank—an experiment to bring the desktop gaming experience directly into a web browser.

- **Client:** TypeScript, Vite, three.js, Rapier
- **Server:** TypeScript (Original Point Blank protocol & PostgreSQL)
- **Matchmaking:** Peer-to-peer via WebRTC, with failover, handoff and rejoin
- **Game modes:** Deathmatch, Bomb Mission, Destroy, HeadHunter, Chaos, the Sniper / Shotgun / Knife presets, and bots
- **Lobby & rooms:** server and channel select, room create/join with rules, countdown, AI seats, vote-kick and vote-leader
- **Items & progression:** shop, inventory and equip, atomic purchases, rank items, missions and mission cards, titles
- **Social:** clan, friends, lobby/room chat with a filter, mute, player and bug reports
- **Game master:** NORMAL / MODERATOR / GAMEMASTER roles, 13 in-game commands, stealth GM
- **Infrastructure:** Distributed servers connected to a single PostgreSQL instance (with per-server categorization and custom names, supporting refreshes without requiring a restart), rate limits, an origin allow-list, and a shared ticket secret.
- **Security:** login and session tokens, per-IP caps, WS origin checks, node-to-node auth on `POST /api/kick`


---

## Prerequisites

| Component | Description |
| :--- | :--- |
| **Node.js** | Version 22.18+ (Node 24 recommended) |
| **Database** | PostgreSQL 16+ or Docker (Port `5433` / `5432`) |
| **Assets** | [Download](https://github.com/fitri-hy/PBLabs/releases) automatically via `npm run download -- --assets --<tag>` or place assets manually in the `public/assets/` folder |

---

## Quick Start

1. **Install dependencies:**

```
npm run install:all
```

2. **Download assets (e.g., Tag 0.0.3):**

```
npm run download -- --assets --0.0.3
```


3. **Set up environment:**

```
cp server/.env.example server/.env.local
```


4. **Run the application:**
```
npm start
```


5. **Open in browser:** `http://localhost:8000`

---

## Main Commands

| Command | Description |
| --- | --- |
| `npm start` | Run server & Vite (both) locally |
| `npm start -- --docker` | Run both with Docker DB |
| `npm start -- --frontend` | Run frontend only (Port 8000) |
| `npm start -- --backend` | Run backend only (Port 8090) |
| `npm start -- --backend --docker` | Run backend only with Docker DB |
| `npm run dev:all` | Alternative command to run server & Vite |
| `npm run typecheck` | Run TypeScript type check |
| `npm run build` | Build production version |
| `npm run status` | Check port & service status |
| `npm run download -- --assets --0.0.1` | Automatically download and extract release assets to `public/` |

---

## Distributed Servers, one database

Servers can be run across multiple machines while sharing the same PostgreSQL database. The primary machine maintains the configuration described above, while additional machines execute the same `node src/main.ts` command, including the `PB_TICKET_SECRET` and `PB_GAME_SERVER_IDS` variables. Clients connect to each game server via the specific machine hosting it; this routing information is retrieved from a centralized configuration (`system_servers.gateway`, provided via the `GET /api/nodes` endpoint).

Each entry includes its own display metadata: `system_servers.name` (the name shown on the server card) and `system_servers.category` (the category used to group servers—this is how servers hosted on different machines are distinguished from those on the primary machine).

This data is read in real-time: you can modify a server's name or reassign it to a different category, then simply press the **refresh** button on the in-game server selection screen. No restart is required.

Refer to **[DISTRIBUTED_SERVERS.md](DISTRIBUTED_SERVERS.md)** for details regarding the architecture, per-node environment settings, and the configuration tools used:

```
node scripts/servers-config.mjs nodes      # which machine carries which server and channels
node scripts/servers-config.mjs add 4 <ip> 39194 Public ws://<ip>:8090
node scripts/servers-config.mjs name 4 "Server New"        # what the card says (live)
node scripts/servers-config.mjs category 4 "Asian"    # the tab it sits under (live)
```

---

## Demo Accounts

| Role | Username | Password |
| :--- | :--- | :--- |
| **GM** | `player` | `player` |
| **Player** | `player1` | `player1` |

---

## Documentation

| Document | What is in it |
| --- | --- |
| **[DISTRIBUTED_SERVERS.md](DISTRIBUTED_SERVERS.md)** | Running the game on several machine against one PostgreSQL: what used to pin everything to one process, the per-node environment, the centralized config tool (`scripts/servers-config.mjs`), the display config (`name` / `category`, no restart), and the rules the config must satisfy |
| **[EVENTS.md](EVENTS.md)** | In-game events: the seven event types and their `system_event_*` tables, the `yyMMddHHmm` date format (UTC), SQL recipes for login / visit / quest / rank-up / boost / xmas and the Play.json playtime event, plus load-and-restart rules |
| **[GM_COMMAND.md](GM_COMMAND.md)** | In-game GM commands: how to run them from lobby or room chat, roles and permissions, enabling the GM role, and the full command list (`:help`, `:host`, `:endbattle`, `:sendmsg`, ...) |

---

## Legal Notice & License

> **Note:** This repository contains source code only. All game assets, protocols, and raw data are the full property of **Zepetto** and are **not covered by the MIT License**. This project is strictly for educational/experimental purposes and is **strictly prohibited** for commercial use.

---

## Local setup on Windows (this repository)

Changes from upstream:

- The game page port comes from `PB_VITE_PORT` (default 4501) and the client finds the server on `VITE_WEB_PORT` (upstream used 8000 and 8090).
- Public host names for the page come from `PB_PUBLIC_HOSTS` (Vite `allowedHosts`).
- `vite preview` uses the same port and host list. Use it instead of the dev server when the page is reachable from the internet.

Port layout used by the team (all in 4501-5000):

| Port | Service |
| --- | --- |
| 4501 | game page (Vite) |
| 4502 | server web front: `/tcp`, `/signal`, `/api` (`PB_WEB_PORT`) |
| 4510-4513 | auth and game TCP listeners (`PB_TS_AUTH_PORT`, `PB_TS_GAME_PORT_BASE`) |
| 4520 | match port advertised to clients (`PB_MATCH_PORT`) |
| 4530 | PostgreSQL, bound to 127.0.0.1 only |

Steps:

1. Node.js 22.18+ and PostgreSQL 16+ (the portable ZIP binaries work, no Docker needed).
2. `npm run install:all`
3. Create the database `pb` on port 4530 and load `db/init/*.sql` in order with `psql`. The only expected error on PostgreSQL 16 is `unrecognized configuration parameter "transaction_timeout"` (the dump comes from PostgreSQL 18). Then run `UPDATE system_servers SET port = 4510 + id;`
4. Copy `.env.example` to `.env.local`, and `server/.env.example` to `server/.env.local`. In `server/.env.local` set `PB_DB_HOST=127.0.0.1`, `PB_DB_PORT=4530`, `PB_WEB_PORT=4502`, `PB_TS_AUTH_PORT=4510`, `PB_TS_GAME_PORT_BASE=4510`, `PB_MATCH_PORT=4520`, and `PB_WEB_ORIGINS` to every page origin you use (for example `http://localhost:4501`).
5. Put the assets in `public/assets/` (the folder is git-ignored).
6. Start the server with `node src/main.ts` in `server/`, and the page with `node node_modules/vite/bin/vite.js` in the root. Then open `http://localhost:4501/`.
