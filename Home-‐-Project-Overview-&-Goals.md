Welcome to the Orbitfall Project wiki!

Use the pages to the right to view different aspects of the project.

# Project Overview & Goals (Orbitfall)

## Summary

**Orbitfall** is a browser-based, real-time **multiplayer 2D space arena game** that combines quick, arcade-style movement and combat with **meaningful progression (levels/upgrades)** and **environmental threats/rewards**. The goal is a “pick up and play” experience (no install) that still has enough depth to keep players coming back.  

**Live:** [https://orbitfall.space/](https://orbitfall.space) 
**Task Board:** [https://github.com/users/MasonR03/projects/1](https://github.com/users/MasonR03/projects/1) 
**Wiki:** [https://github.com/MasonR03/Capstone_Project/wiki](https://github.com/MasonR03/Capstone_Project/wiki) 

---

## The Problem We’re Solving

A lot of web-based 2D arcade games are great for short bursts, but often become repetitive once players learn the basics. Many titles prioritize fast action while lacking **strategic depth**, **progression that matters**, and **variety in encounters**, which hurts long-term engagement and replayability. Orbitfall aims to close that gap by pairing fast-paced gameplay with upgrades and environmental interactions that create more interesting decisions and less predictable fights.  

---

## Who Benefits (Target Users / Stakeholders)

**Target users**

* Players who enjoy casual, fast-paced web games like *slither.io*, *agar.io*, or *tagpro* and want a more skill + upgrade-focused experience. 
* Students taking quick breaks, people on lunch breaks, and anyone wanting low-friction competitive gameplay in a browser. 

**Stakeholders**

* The Orbitfall development team (implementation + delivery of MVP/Alpha). 
* Course instructors/graders evaluating completeness, stability, and demo readiness. 

---

## What Orbitfall Is (High-Level Solution)

Orbitfall runs as a **client–server multiplayer game**:

* **Browser client (Phaser):** rendering, input, HUD/menus, and sending player inputs. 
* **Authoritative Node.js backend (Socket.IO):** owns the game simulation, state updates, and core multiplayer logic to keep gameplay consistent and reduce cheating. 
* **Persistence + accounts:** user login and saved progression backed by PostgreSQL (RDS) via Prisma, with auth/session handling via SuperTokens. 

---

## What “Success” Looks Like (Alpha / MVP)

For Winter term, success means Orbitfall delivers an end-to-end, playable loop with **persistence + progression + PvP**, plus enough stability/polish for a clean demo. 

### Demo Checklist (MVP/Alpha)

A grader (or new player) should be able to:

**Account + Persistence**

* [ ] Create an account / log in.
* [ ] Play a session, make progression/upgrades, log out, then return later with progress intact. 

**Core Gameplay Loop**

* [ ] Join a match and control a ship (movement/flight feels responsive).
* [ ] Earn points/XP from gameplay (ex: collecting stars and/or other objectives).  
* [ ] Level up and apply upgrades through an in-game UI (clear feedback that upgrades changed the ship). 

**PvP Combat (Competitive Core)**

* [ ] Engage another player using weapons (shooting + hit detection).
* [ ] Take and deal damage (including shields/defensive mechanics if enabled).
* [ ] Combat feels “fair enough” for a demo (no obvious desync/latency issues dominating play). 

**PvE / Environment (Arena Variety)**

* [ ] Encounter environmental hazards (ex: obstacles/asteroids) that impact gameplay.
* [ ] Arena is dynamic enough that fights aren’t purely “player vs player in empty space.” 

**Match Structure**

* [ ] Supports a **free-for-all** flow (not locked to teams). 

**Deployment / Stability**

* [ ] The current live build is accessible in a modern desktop browser and runs without obvious crashes during a short play session. 

---

## Out of Scope (For MVP/Alpha)

These are explicitly not required for the MVP/Alpha target:

* Multiple arenas + arena selection (stretch goal)
* Special game modes (CTF, team modes, custom challenges, etc.) 

---

## Current Status (Entering Winter Term)

A playable foundation already exists: players can connect in multiplayer, fly around the arena, and collect stars; basic UI work and multiplayer connectivity improvements are in place, and CI/CD deploys production builds to AWS from GitHub.