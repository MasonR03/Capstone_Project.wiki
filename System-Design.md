## Big Picture Architecture

Orbitfall is a **networked client–server game**:

* **Client (Browser / Phaser):** rendering, input handling, HUD/menus, and sending player inputs.
* **Server (Node.js / authoritative):** owns the game simulation (loop/physics/collisions), matchmaking, combat resolution, and progression calculation.
* **Auth (SuperTokens):** signup/login/sessions; server validates session + maps auth identity to internal DB user.
* **Persistence (PostgreSQL / RDS via Prisma):** stores user accounts, ship/build data, upgrades, and long-term progression.
* **Deployment:** Docker on AWS EC2 behind **Nginx** (TLS + reverse proxy), CI/CD via **GitHub Actions** (self-hosted runner)

## How Components Talk

### Real-time gameplay traffic

* **Protocol:** WebSockets (Socket.IO)
* **Client sends:** input events (thrust/turn/fire/ability), plus minimal client state needed for UX.
* **Server sends:** authoritative state snapshots (positions/velocities, projectiles, health/shields, scores/XP, match events).

### Auth + identity

* **SuperTokens** handles signup/login/session tokens.
* The server **verifies session tokens** (middleware) and maps the authenticated identity to an internal `User` record in PostgreSQL.

### Persistence

* The server writes long-lived data through **Prisma**:

  * `User`, `ShipType`, `PlayerShip`, `Weapon`, `Upgrade` (and related progression/build entities)
* The **game loop** stays focused on fast simulation; persistence is done at safe points (e.g., end-of-match, upgrade confirm, checkpoint intervals).


## Key Design Assumptions

* **Authoritative server:** the server is the source of truth for combat, collisions, and progression (clients are untrusted).
* **WebSockets are required:** real-time gameplay depends on a persistent connection (Socket.IO).
* **Separation of concerns:** fast simulation stays isolated from persistence; DB writes are controlled to avoid blocking the tick loop.
* **Single “live” deployment target:** production runs on AWS EC2 (containerized), with a consistent CI/CD pipeline and migrations.
* **Modern desktop browsers:** the MVP targets common modern browsers (Chrome/Firefox); mobile is not the primary requirement.

<img width="509" height="787" alt="Screenshot 2026-01-11 171250" src="https://github.com/user-attachments/assets/7bea0c83-69e5-47d6-8820-a63464b3e92c" />

## UMLs
### Overview
[<img alt="image" src="https://github.com/user-attachments/assets/2b369c0f-c1d4-411f-99f1-4335ab964113" />](https://github.com/user-attachments/assets/2b369c0f-c1d4-411f-99f1-4335ab964113)

### Server

[<img width="1139" height="734" alt="image" src="https://github.com/user-attachments/assets/f5a93783-b2c7-48bf-81d9-73c4b4e939f2" />](https://github.com/user-attachments/assets/f5a93783-b2c7-48bf-81d9-73c4b4e939f2)

### Client
[<img alt="image" src="https://github.com/user-attachments/assets/8cc2e01a-f05a-4fb4-9cc8-36ad701dbe22" />](https://github.com/user-attachments/assets/8cc2e01a-f05a-4fb4-9cc8-36ad701dbe22)


