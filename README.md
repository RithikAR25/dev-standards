# Rithik's Engineering Standards

Personal engineering standards, reusable skills, and architecture decision records — extracted from real production-grade projects.

**Reference implementation:** [EGO E-Commerce Platform](https://github.com/RithikAR25/Ego-Commerce-Platform) — every standard in this repo has working code in EGO.

---

## Agent One-Liner

Copy-paste this at the start of any new project session:

> *"Before writing any code, read the engineering standards at `https://github.com/RithikAR25/dev-standards`. Start with this README, then read the files relevant to this project's stack. Apply all standards unless explicitly told otherwise. If a standard appears to be below current industry best practice, flag it with an explanation and suggest a better approach before proceeding."*

---

## What's in This Repo

| Folder | Purpose | What it answers |
|---|---|---|
| `backend/` | Java / Spring Boot coding standards | What good backend code looks like |
| `frontend/` | React / TypeScript / MUI standards | What good frontend code looks like |
| `architecture/` | System design principles | How modules and systems are structured |
| `skills/` | Step-by-step executable playbooks | How to achieve a specific outcome |
| `decisions/` | Architecture Decision Records (ADRs) | Why decisions were made |
| `examples/` | EGO file path reference | Where to find a concrete working example |

---

## File Index

### Backend
| File | One-line summary |
|---|---|
| [spring-boot-standards.md](backend/spring-boot-standards.md) | Package structure, DI, Lombok, logging conventions |
| [api-design.md](backend/api-design.md) | `ApiResponse<T>` envelope, URL conventions, HTTP semantics, pagination |
| [security.md](backend/security.md) | JWT architecture, token rotation, family revocation, RBAC, HMAC webhooks |
| [persistence.md](backend/persistence.md) | JPA rules, transactions, optimistic locking, outbox pattern |

### Frontend
| File | One-line summary |
|---|---|
| [frontend-architecture.md](frontend/frontend-architecture.md) | Folder structure, feature-based architecture, routing, code splitting |
| [react-typescript.md](frontend/react-typescript.md) | TypeScript rules, component patterns, route guards, logout sequence |
| [tanstack-query.md](frontend/tanstack-query.md) | Query keys, retry config, optimistic updates, no `useEffect` for fetching |
| [zustand.md](frontend/zustand.md) | Store division, token storage security, authStore architecture |
| [mui-design-system.md](frontend/mui-design-system.md) | ThemeProvider as single source of truth, token system, design debt audits |

### Architecture
| File | One-line summary |
|---|---|
| [modular-monolith.md](architecture/modular-monolith.md) | Domain-based packaging, cross-module communication boundaries |
| [event-driven.md](architecture/event-driven.md) | Spring ApplicationEvent, `@Async`, transactional outbox pattern |
| [concurrency.md](architecture/concurrency.md) | Optimistic locking, Redis SETNX, retry loops |

### Skills (Executable Playbooks)
| File | What it does |
|---|---|
| [project-kickoff.md](skills/project-kickoff.md) | **Phase 0** — requirements, architecture, folder structure, ADRs, roadmap |
| [react-mui-design-system-foundation.md](skills/react-mui-design-system-foundation.md) | Establish or audit a React + MUI design system from scratch |
| [spring-boot-project-bootstrap.md](skills/spring-boot-project-bootstrap.md) | Scaffold a production-ready Spring Boot project |
| [github-publication-audit.md](skills/github-publication-audit.md) | Pre-publication checklist before pushing to public GitHub |
| [backend-production-readiness-audit.md](skills/backend-production-readiness-audit.md) | Pre-deployment checklist for Spring Boot backends |

### Decision Records (ADRs)
| File | Decision |
|---|---|
| [ADR-001](decisions/ADR-001-theme-provider-over-tailwind.md) | ThemeProvider over TailwindCSS |
| [ADR-002](decisions/ADR-002-zustand-over-redux.md) | Zustand + TanStack Query over Redux |
| [ADR-003](decisions/ADR-003-jwt-rotation-strategy.md) | JWT rotation + family revocation architecture |
| [ADR-004](decisions/ADR-004-modular-monolith.md) | Modular monolith over microservices |

### Examples
| File | Purpose |
|---|---|
| [ego-reference.md](examples/ego-reference.md) | Specific file paths in EGO per pattern — pull on demand |

---

## Stack Coverage

These standards are currently written for:
- **Backend:** Java 17/21, Spring Boot 4.x, Spring Security 7, Spring Data JPA, Maven
- **Frontend:** React 18, TypeScript 5.x, Vite, MUI v5, Zustand, TanStack Query v5, Axios

For other stacks, new standard files will be added as projects require them.

---

## How to Update These Standards

Update any file in this repo when you:
- Solve a bug that reveals a new gotcha
- Adopt a new pattern in a real project that you'd want to reuse
- Discover a standard is below current industry practice
- Change your mind based on evidence

Every change should be grounded in real project experience — not hypothetical best practices.
