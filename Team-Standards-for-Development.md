# Team Standards for Development (Orbitfall)

## Team Communication Standards

* **Primary Communication:** Discord for daily coordination and progress updates.

* **Task Management:** GitHub Projects Kanban board for sprint tracking (https://github.com/users/MasonR03/projects/1).
* **Code & Documentation:** All commits must include concise summaries and relevant comments.

* **Availability:** Members should post notice in Discord when unavailable for >24 hours.

---

## Coding Standards

* **Languages:**

  * Frontend: JavaScript (Phaser 3, HTML5, CSS).
  * Backend: TypeScript (Node.js, Socket.IO, Prisma).

* **Linting & Formatting:**

  * ESLint and Prettier enforced on commit via Git hooks.
  * All code must pass `npm run lint` before merging.
* **Comments:**

  * Use JSDoc-style comments for functions and class definitions.
  * Inline comments only when logic is non-obvious.

---

## Testing Plan & How to Run Tests

* **Unit Tests:**

  * Written using Jest for backend and key gameplay logic.
  * Run with `npm test` in `/server` directory.
* **Integration Tests:**

  * Run via simulated client connections to verify multiplayer synchronization and persistence.
* **Manual QA:**

  * Developers perform short 5–10 minute playtests after each merged feature.
  * UI/UX and performance validated manually on Chrome and Firefox.
* **Test Data:**

  * Uses seeded test database populated with dummy player accounts (`player1@test`, etc.) for consistency.

---

## Branching & Release Standards

* **Main Branches:**

  * `main` → stable production build.
  * `develop` → integration branch for completed sprint features.
* **Feature Workflow:**

  1. Create branch: `feature/<short-description>`
  2. Commit frequently with descriptive messages.
  3. Open Pull Request into `develop`.
  4. Merge only after code review and CI passes.
* **Versioning:**

  * Semantic Versioning (MAJOR.MINOR.PATCH).
  * Example: `v0.2.1` = second sprint feature release, first patch.
* **Release Checklist:**

  * All CI tests pass.
  * Build deploys correctly to AWS environment.
  * Demo checklist confirmed functional.
  * Version tag created and pushed.

---

## Code Review Process

* **Pull Requests (PRs):** Required for all merges to `develop` or `main`.
* **Reviewers:** At least two teammate other than the author.

---

## CI/CD Pipeline Overview

* **CI/CD Platform:** GitHub Actions.
* **Build Process:**

  * On every push or PR → run ESLint, build test, and backend Jest tests.
  * `main` branch deploys automatically to **AWS EC2** via Docker container.

* **Responsibilities:**

  * **Mason:** CI/CD pipeline, server infrastructure, and deployment management.
  * **Kevin:** Auth, DB schema, and API testing.
  * **Xylia:** UI/HUD gameplay verification and asset integration.
  * **Adrian:** Gameplay logic testing and frontend event handling.

---

**Last Updated:** 1-11-26 Winter 2026 – CS 462 Capstone Team Orbitfall

**Maintainers:** Mason Rauschkolb, Xylia Rippy, Kevin Olson, Adrian Lafita