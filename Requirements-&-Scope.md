# Requirements & Scope (Orbitfall)

This page condenses the **core requirements**, **in-scope features**, **success metrics**, and **project risks** for Orbitfall. It’s intended to keep the term plan feasible and to ensure testing maps directly to what we claim we’re building.

---

## Product Scope

### In Scope (Alpha / MVP)

**Core gameplay (real-time multiplayer arena)**

* Browser-based client (no install) with responsive ship movement and moment-to-moment gameplay.
* Real-time multiplayer matches running on an **authoritative server** (server owns truth; clients render + send input).

**Account + persistence**

* Login / account system.
* Saved progress/builds so a player can leave and return later without losing progression.

**Progression + upgrades**

* XP/points earned through play.
* Upgrade/leveling UI that meaningfully changes stats/build outcomes (tiers/classes/upgrades).

**PvP combat loop**

* Shooting + hit detection + damage.
* Defensive mechanics (e.g., shields).
* Balance iteration so fights feel “playable and fair” for demo.

**PvE / environmental interaction**

* Environmental challenges that create variety beyond pure PvP (e.g., hazards/obstacles, loot/rewards).

**Mode**

* Transition/target state is **Free-For-All (FFA)** PvP/PvE arena experience.

---

### Out of Scope (For MVP)

* Multiple arenas + arena selection (stretch goal)
* Special game modes (team-based, capture-the-flag, custom challenges, etc.)

---

## Key User Stories (Testing Anchors)

* **Account + Persistence:** As a player, I want to **log in** and have my progress/build saved so I can return later without losing upgrades.
* **Upgradeable Build System:** As a player, I want to **earn points/XP and apply upgrades** so my ship feels meaningfully customizable.
* **Combat Loop:** As a player, I want satisfying **PvP combat (weapons, shields, damage)** so the game has a competitive core.
* **PvE Hazards + Rewards:** As a player, I want **environmental threats and rewards** so the arena has variety and strategy.

---

## Non-Functional Requirements & Success Metrics (Term Targets)

These are the “how well it works” requirements we aim to hit for the final demo:

**Responsiveness**

* Inputs feel immediate (no noticeable “stuck” controls).
* Movement/combat remains playable under normal campus/home internet conditions.

**Reliability**

* A match session should run without crashes during a standard demo playthrough (create account → join match → fight → earn XP → apply upgrades).

**Consistency**

* Server-authoritative outcomes: damage, death/respawn, and progression updates should match what players see on-screen (no major desync).

**Compatibility**

* Works on modern desktop browsers (at minimum Chrome + Firefox) at common desktop/laptop resolutions.

> Note: Exact “target players per match” and minimum client hardware are historically underspecified—until locked, we treat these as tuning constraints and test progressively with playtests + multi-client simulation.

---

## Detailed Feature Notes (Condensed Specs)

* **Auth:** Sign up / login / session handling integrated with gameplay and progression.
* **Persistence model:** Separate “fast game state” (movement/projectiles) from “long-lived data” (users, ships/builds, upgrades, progression).
* **Combat:** Authoritative hit/damage; client shows effects/feedback; server resolves truth.
* **Progression:** Clear upgrade UI + persistent saved loadout/build.

---

## Key Risks & Mitigations

**Latency / desync in PvP**

* *Risk:* Hit detection and damage authority may feel unfair under latency.
* *Mitigation:* Server-authoritative damage; iterate on prediction/feel; frequent playtests focused on combat fairness.

**Progression/persistence correctness**

* *Risk:* Players lose progress (achievements/skins/upgrades) due to bugs or schema changes.
* *Mitigation:* Add tests around persistence flows; validate migrations; use a repeatable release pipeline and DB backups where feasible.

**UI/UX complexity**

* *Risk:* Upgrade/class UI becomes confusing or brittle.
* *Mitigation:* Keep upgrade UX minimal for MVP; validate with short guided playtests and iterate.

**Browser performance variance**

* *Risk:* Lower-end machines struggle (FPS drops, input lag).
* *Mitigation:* Optimize entity counts/effects; test on at least one “average laptop” and tune defaults.

**Deployment dependencies**

* *Risk:* AWS/infra issues delay sprint goals.
* *Mitigation:* CI/CD automation + staged environments; avoid last-minute architectural changes close to release.

**Schedule risk**

* *Risk:* Work/other courses reduce dev time late term.
* *Mitigation:* Prioritize Sprint 1 persistence + Sprint 2 PvP loop; Sprint 3 polish only after core loop is stable.

---

## Important Resources

* **Project Overview & Goals:** `[[Project Overview & Goals]]`
* **Task Board:** [https://github.com/users/MasonR03/projects/1](https://github.com/users/MasonR03/projects/1)
* **Live Environment:** [https://orbitfall.space/](https://orbitfall.space)
* **Requirements Document (CS461):** *(https://docs.google.com/document/d/1v_7_oIgI4g3wqpCAAAk596qOb5UItz2iEY1LlTpORbY/edit?usp=sharing)*

