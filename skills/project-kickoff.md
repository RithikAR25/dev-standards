# Skill — Project Kickoff (Universal Phase 0)

**Run this skill before writing a single line of code on any new project.**

It ensures the project is architecturally grounded, well-documented from day one, and aligned with the standards in this repo. Output is a complete project skeleton, ADRs, and a roadmap — not code.

> **This skill answers:** *"We have an idea. Where do we start?"*

---

## Phase 1 — Gather Requirements

Before anything else, collect and document these five things:

1. **Problem statement:** What problem does this project solve? (one clear sentence — if you can't say it in one sentence, the scope is not defined)
2. **Primary users:** Who uses this? (customer-facing public, internal employees, admin-only, third-party API clients)
3. **Top 5 features for v1:** No more than 5. Everything else is v2.
4. **Hard constraints:** Deadline? Must-use technology? Existing systems to integrate with?
5. **Definition of done:** What does a successful launch look like?

**Output:** Create `docs/requirements.md` with these five sections filled in.

---

## Phase 2 — Identify Project Type

Classify the project to select the right architectural template:

| Type | Signals | Default Architecture |
|---|---|---|
| **Full-stack web app** | User auth, product catalog, orders, public + private routes | React + Spring Boot + MySQL + Docker |
| **Admin-only internal tool** | No public traffic, CRUD-heavy, small user base | React + Spring Boot (skip Elasticsearch, skip Redis) |
| **API-only backend** | No UI, consumed by mobile/third-party clients | Spring Boot only, OpenAPI docs |
| **Content/marketing site** | No auth, no DB, SEO-critical | Next.js or plain HTML |
| **Mobile backend** | Native app clients, real-time features | Spring Boot + Redis + WebSockets |

---

## Phase 3 — Select Architecture

For each architectural dimension, make an explicit decision and note WHY:

| Dimension | Options | Note WHY — it becomes an ADR |
|---|---|---|
| Backend framework | Spring Boot, Node/Express, FastAPI | |
| Frontend framework | React + Vite, Next.js, none | |
| Primary database | MySQL, PostgreSQL, MongoDB | |
| Caching layer | Redis, in-memory, none | |
| Search layer | Elasticsearch, DB full-text, none | |
| File storage | Cloudinary, S3, local | |
| Email | SendGrid, SES, SMTP | |
| Payments | Razorpay, Stripe, none | |
| Auth model | JWT stateless, session-based, OAuth | |
| Deployment target | Docker Compose, Railway, Render, AWS | |

---

## Phase 4 — Create Folder Structure

Generate the empty project skeleton before writing any business logic.

**Backend skeleton:**
```
src/main/java/com/{company}/{app}/
├── common/
│   ├── exception/   ← BaseException subclasses + GlobalExceptionHandler
│   └── response/    ← ApiResponse<T>, ApiError
└── {first-feature}/
    ├── entity/
    ├── repository/
    ├── service/
    ├── controller/
    ├── dto/
    │   ├── request/
    │   └── response/
    └── enums/
```

**Frontend skeleton:**
```
src/
├── api/client.ts
├── components/
├── features/
├── pages/
├── providers/
├── router/
├── store/
├── theme/
├── types/
└── utils/
```

**Infrastructure:**
- `docker-compose.yml` — all required services (MySQL, Redis, etc.)
- `.env.example` — all required env var names with comments
- `.gitignore` — ensure `.env`, `target/`, `node_modules/`, etc. are ignored

---

## Phase 5 — Create ADRs

For every major decision made in Phase 3, write an ADR.

**First check:** Does a matching ADR already exist in `dev-standards/decisions/`? If yes, reference it. If no, write a new one following the standard format:

```markdown
# ADR-NNN — [Title]
**Date:** YYYY-MM-DD
**Status:** Accepted

## Context
[The situation that required a decision]

## Decision
[What was decided]

## Rationale
[Why this was chosen — specific to this project's constraints]

## Consequences
[What becomes easier, what becomes harder]

## Alternatives Considered
[What else was evaluated and why rejected]
```

Create `docs/decisions/` in the new project for project-specific ADRs.

---

## Phase 6 — Define Standards Scope

1. Identify which standard files from `dev-standards` apply to this project's stack
2. Create `docs/AGENT_CONTEXT/AGENT_INSTRUCTIONS.md` with:
   - Link to `dev-standards` repo
   - Which specific files apply
   - Any project-specific deviations from the standard (and why)
3. Create `docs/AGENT_CONTEXT/TECH_STACK.md` listing every technology and version
4. Create `docs/AGENT_CONTEXT/ARCHITECTURE_RULES.md` with the top 10 project-specific rules

---

## Phase 7 — Create Roadmap

Write `docs/ROADMAP.md` with development phases:

```markdown
# Project Roadmap

## Phase 0 — Kickoff (this skill)
**Objective:** Project skeleton, ADRs, standards, roadmap
**Done when:** Folder structure exists, docker-compose runs, AGENT_CONTEXT is populated

## Phase 1 — Infrastructure + Auth
**Objective:** Common layer, security, first working /health endpoint
**Scope:** ApiResponse<T>, exceptions, SecurityConfig, JWT, RefreshToken rotation
**Done when:** `POST /api/v1/auth/login` returns a signed JWT

## Phase 2 — Core Feature
**Objective:** The most important domain is working end-to-end
**Scope:** [Feature name], basic CRUD, basic UI
**Done when:** A user can complete the primary user journey

...

## Phase Final — Production Hardening
**Objective:** Secure, observable, deployable
**Scope:** GitHub publication audit, backend production audit, README, seed data
**Done when:** A new developer can clone → configure → run in under 30 minutes
```

---

## Phase 8 — Create Implementation Plan for Phase 1

Write a detailed `implementation_plan.md` for the first development phase:
- List every file to create, in dependency order (infrastructure before features)
- Define a verify step after each major milestone
- Note any open questions or risks
- Commit the plan before writing code

**Output checklist:**
- [ ] `docs/requirements.md`
- [ ] `docker-compose.yml`
- [ ] `.env.example`
- [ ] `.gitignore`
- [ ] Backend skeleton (empty package structure)
- [ ] Frontend skeleton (empty `src/` structure)
- [ ] `docs/decisions/` (at least 1 ADR for key tech choices)
- [ ] `docs/AGENT_CONTEXT/AGENT_INSTRUCTIONS.md`
- [ ] `docs/AGENT_CONTEXT/TECH_STACK.md`
- [ ] `docs/ROADMAP.md`
- [ ] `implementation_plan.md` for Phase 1
