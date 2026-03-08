# 🤖 Cursor AI Rules — Engineering Playbook

This repository contains the **Cursor AI ruleset** for a production-grade AI SaaS Platform. These rules are enforced by Cursor AI across every code generation session, ensuring that every engineer (human or AI) follows the same architecture, security, quality, and style standards.

> **Every rule in `.cursor/rules/` is loaded and applied automatically or on-demand by Cursor AI. Read this document before contributing.**

---

## 📁 Repository Structure

```
.
├── .cursor/
│   └── rules/
│       ├── 00-global-architect.mdc     ← Always applied — core engineering mindset
│       ├── 10-backend-fastapi.mdc      ← FastAPI backend conventions
│       ├── 20-frontend-nextjs.mdc      ← Next.js frontend conventions
│       ├── 30-database-postgres.mdc    ← PostgreSQL & repository layer rules
│       ├── 40-cache-redis.mdc          ← Redis caching & queue rules
│       ├── 50-rag-system.mdc           ← Retrieval-Augmented Generation (RAG) rules
│       ├── 60-agents.mdc               ← AI agent & tool orchestration rules
│       ├── 70-security.mdc             ← Always applied — security rules
│       ├── 80-testing-quality.mdc      ← Always applied — testing & code quality
│       ├── 90-devops-docker-aws.mdc    ← Docker, CI/CD, and AWS deployment rules
│       └── 99-response-style.mdc       ← Always applied — AI response style guide
└── docs/
    ├── PRD.md                          ← Product Requirements Document
    ├── ARCHITECTURE.md                 ← Architecture overview
    ├── API_SPEC.md                     ← API specification
    ├── DB_SCHEMA.md                    ← Database schema reference
    └── DEPLOYMENT.md                   ← Deployment guide
```

---

## 🏗️ Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER                                 │
│                                                                     │
│   ┌─────────────────────────────────────────────────────────────┐   │
│   │              Next.js Frontend  (Rule: 20)                   │   │
│   │   app/ · components/ · features/ · hooks/ · services/       │   │
│   └───────────────────────────┬─────────────────────────────────┘   │
└───────────────────────────────┼─────────────────────────────────────┘
                                │ HTTPS / REST / WebSocket
┌───────────────────────────────┼─────────────────────────────────────┐
│                        API LAYER                                    │
│                                                                     │
│   ┌───────────────────────────▼─────────────────────────────────┐   │
│   │              FastAPI Backend  (Rule: 10)                     │   │
│   │                                                              │   │
│   │   backend/api/routes/          ← Thin HTTP handlers          │   │
│   │   backend/api/dependencies/    ← Auth, pagination, DI        │   │
│   │   backend/schemas/             ← Pydantic request/response   │   │
│   └───────────────────────────┬─────────────────────────────────┘   │
└───────────────────────────────┼─────────────────────────────────────┘
                                │
┌───────────────────────────────┼─────────────────────────────────────┐
│                      SERVICE LAYER                                  │
│                                                                     │
│   ┌───────────────────────────▼─────────────────────────────────┐   │
│   │              Business Logic Services  (Rule: 00, 10)         │   │
│   │                                                              │   │
│   │   backend/services/            ← Domain business logic       │   │
│   │   backend/core/                ← Config, base classes        │   │
│   │   backend/utils/               ← Shared utilities            │   │
│   └──────────┬──────────────────────────┬───────────────────────┘   │
└──────────────┼──────────────────────────┼───────────────────────────┘
               │                          │
       ┌───────▼───────┐         ┌────────▼────────┐
       │  PERSISTENCE  │         │  AI/AGENT LAYER │
       │               │         │                 │
       │ ┌───────────┐ │         │ ┌─────────────┐ │
       │ │PostgreSQL │ │         │ │  RAG System │ │ ← Rule: 50
       │ │(Rule: 30) │ │         │ │             │ │
       │ │           │ │         │ │ Ingestion   │ │
       │ │repositories│ │        │ │ Chunking    │ │
       │ │models/    │ │         │ │ Embedding   │ │
       │ │migrations/│ │         │ │ Retrieval   │ │
       │ └───────────┘ │         │ │ Reranking   │ │
       │               │         │ │ Generation  │ │
       │ ┌───────────┐ │         │ └─────────────┘ │
       │ │  Redis    │ │         │                 │
       │ │(Rule: 40) │ │         │ ┌─────────────┐ │
       │ │           │ │         │ │ AI Agents   │ │ ← Rule: 60
       │ │ Cache     │ │         │ │             │ │
       │ │ Queues    │ │         │ │ Planner     │ │
       │ │ Rate Limit│ │         │ │ Executor    │ │
       │ └───────────┘ │         │ │ Tools       │ │
       └───────────────┘         │ │ Memory      │ │
                                 │ └─────────────┘ │
                                 └─────────────────┘
                                          │
┌─────────────────────────────────────────┼───────────────────────────┐
│                    INFRASTRUCTURE LAYER                             │
│                                                                     │
│   ┌─────────────────────────────────────▼───────────────────────┐   │
│   │         Docker + AWS + CI/CD  (Rule: 90)                     │   │
│   │                                                              │   │
│   │   Docker (multi-stage) · ECS/EKS · S3 · RDS · ElastiCache   │   │
│   │   GitHub Actions CI/CD · IAM least-privilege · CloudWatch    │   │
│   └─────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘

════════════════════════════════════════════════════════════════════════
  Cross-Cutting Concerns (Always Applied)
  🔐 Security (Rule: 70)  ·  🧪 Testing (Rule: 80)  ·  🎨 Style (Rule: 99)
════════════════════════════════════════════════════════════════════════
```

---

## 📋 Rule Reference

### 🌐 `00-global-architect.mdc` — Always Applied
**Core mindset and engineering defaults for every file in the repo.**

| Principle | Rule |
|-----------|------|
| Architecture-first | Think like an architect, implement like a senior engineer |
| Clean architecture | Routes → Services → Repositories → Database |
| Naming | Clear, typed, self-documenting names |
| Logging | Structured logging on all critical paths |
| Config | Environment-based only; no hardcoded secrets |
| Docs alignment | Always check `docs/PRD.md`, `ARCHITECTURE.md`, `API_SPEC.md` before implementing |

---

### ⚙️ `10-backend-fastapi.mdc` — Glob: `backend/**`, `api/**`
**FastAPI backend layer conventions.**

| Layer | Location | Responsibility |
|-------|----------|----------------|
| Routes | `backend/api/routes/` | HTTP only — no business logic |
| Dependencies | `backend/api/dependencies/` | Auth, pagination, DI |
| Services | `backend/services/` | All business logic |
| Repositories | `backend/repositories/` | All DB access |
| Models | `backend/models/` | ORM models |
| Schemas | `backend/schemas/` | Pydantic I/O |
| Core | `backend/core/` | Config, base classes |
| Utils | `backend/utils/` | Shared helpers |

**Key rules:** Versioned APIs (`/api/v1/`), proper HTTP status codes, no raw DB errors to clients, async I/O, paginated list endpoints.

---

### 🖥️ `20-frontend-nextjs.mdc` — Glob: `frontend/**`, `src/**`
**Next.js + TypeScript frontend conventions.**

| Layer | Location | Responsibility |
|-------|----------|----------------|
| Pages/App | `frontend/app/` | Routing and layouts |
| Components | `frontend/components/` | Reusable UI |
| Features | `frontend/features/` | Feature modules |
| Hooks | `frontend/hooks/` | Shared React hooks |
| Services | `frontend/services/` | API client layer |
| Types | `frontend/types/` | Shared TypeScript types |

**Key rules:** TypeScript everywhere, no hardcoded API URLs, handle loading/error/empty states, accessible semantic HTML.

---

### 🗄️ `30-database-postgres.mdc` — Glob: `backend/models/**`, `backend/repositories/**`
**PostgreSQL schema design and repository layer rules.**

| Rule | Detail |
|------|--------|
| Schema | Every entity needs `id`, `created_at`, `updated_at` |
| Migrations | All schema changes via migration files — no manual edits |
| Repositories | All DB access through the repository layer only |
| Safety | Parameterized queries, no N+1 patterns, transactions for multi-write |
| Multi-tenancy | Always consider tenant isolation in schema design |

---

### ⚡ `40-cache-redis.mdc` — Glob: `backend/**`, `workers/**`
**Redis caching and queue rules.**

| Usage | Rule |
|-------|------|
| Caching | Intentional TTLs, explicit invalidation, no sensitive data without encryption |
| Queues | Idempotent workers, careful retry logic, no infinite loops |
| Access | Wrap in dedicated cache utilities — no raw calls scattered across code |
| Naming | Stable, documented key naming conventions |

---

### 🧠 `50-rag-system.mdc` — Glob: `ai/**`, `rag/**`, `retrieval/**`
**RAG pipeline architecture and rules.**

```
Document Input
      │
      ▼
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│ Ingestion│───▶│  Parse & │───▶│  Chunk & │───▶│  Embed & │
│ Pipeline │    │ Sanitize │    │ Metadata │    │  Index   │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                                                      │
                                               ┌──────▼──────┐
                                               │ Vector Store│
                                               └──────┬──────┘
                                                      │
                              Query ─────────────────▶│
                                               ┌──────▼──────┐
                                               │  Retrieve + │
                                               │   Rerank    │
                                               └──────┬──────┘
                                                      │
                                               ┌──────▼──────┐
                                               │   Context   │
                                               │  Assembly   │
                                               └──────┬──────┘
                                                      │
                                               ┌──────▼──────┐
                                               │   Answer    │
                                               │ Generation  │
                                               └─────────────┘
```

**Key rules:** Deterministic chunking, preserve source metadata, grounded answers only, configurable `top_k`/filters/score thresholds, never mix ingestion code with generation code.

---

### 🤖 `60-agents.mdc` — Glob: `ai/**`, `agents/**`, `tools/**`
**AI agent and tool orchestration rules.**

```
┌──────────────────────────────────────────┐
│              Agent System                │
│                                          │
│  ┌──────────┐       ┌────────────────┐   │
│  │ Planner  │──────▶│   Executor     │   │
│  └──────────┘       └───────┬────────┘   │
│                             │            │
│                    ┌────────▼─────────┐  │
│                    │  Tool Registry   │  │
│                    │ ┌─────────────┐  │  │
│                    │ │ Tool        │  │  │
│                    │ │ - input sch.│  │  │
│                    │ │ - output sch│  │  │
│                    │ │ - fail behav│  │  │
│                    │ └─────────────┘  │  │
│                    └────────┬─────────┘  │
│                             │            │
│               ┌─────────────▼──────┐     │
│               │  Memory / State    │     │
│               │ Short-term | LTM   │     │
│               └────────────────────┘     │
└──────────────────────────────────────────┘
```

**Key rules:** Agents access external systems only through validated tools, structured outputs in production, no unrestricted agent actions, prompt templates stored separately from orchestration code.

---

### 🔐 `70-security.mdc` — Always Applied
**Security rules enforced across every file.**

| Category | Rules |
|----------|-------|
| Secrets | Never hardcode — use env vars or secret managers |
| Logging | Never log passwords, tokens, or sensitive content |
| Inputs | Validate and sanitize all user inputs, uploads, URLs, and prompts |
| Auth | Enforce auth/authz on all protected resources |
| API | Rate-limit sensitive and expensive endpoints |
| AI-specific | Prompt injection resistance, validate tool I/O, restrict by policy |
| Infra | Least-privilege IAM, no exposed internal services |

---

### 🧪 `80-testing-quality.mdc` — Always Applied
**Testing philosophy and code quality standards.**

| Test Type | When to Write |
|-----------|---------------|
| Unit tests | All non-trivial service methods |
| Auth tests | All auth and permission-sensitive flows |
| Integration tests | APIs, repositories, cross-boundary workflows |
| RAG/Agent tests | Orchestration-level logic where feasible |
| Edge cases | Validation, failure paths, and empty states |

**Key rules:** Deterministic tests, mock external services, no live API calls in test flows, linting and formatting enforced everywhere.

---

### 🚀 `90-devops-docker-aws.mdc` — Glob: `infra/**`, `docker/**`, `.github/**`
**Docker, CI/CD, and AWS deployment rules.**

```
Developer Push
      │
      ▼
┌─────────────────────────────┐
│       CI Pipeline           │
│  Lint → Test → Build → Push │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│     Docker Multi-Stage      │
│  Builder → Runtime Image    │
│  (No secrets baked in)      │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│           AWS               │
│  ECS/EKS · RDS · Redis      │
│  S3 · CloudWatch · IAM      │
│  dev / staging / prod envs  │
└─────────────────────────────┘
```

**Key rules:** Reproducible builds, environment-driven config, health checks, structured logs, least-privilege IAM, rollback-safe deployments, separate environments for dev/staging/prod.

---

### 🎨 `99-response-style.mdc` — Always Applied
**How Cursor AI should respond when generating code.**

| Behavior | Rule |
|----------|------|
| Changes | Precise, minimal, production-ready |
| Files | Generate only what is necessary |
| Architecture | Briefly explain when it matters |
| Large tasks | Break into clean phases, always produce usable code |
| Follow-ups | Mention env files, migrations, tests, docs that need updating |

---

## 🚦 Rule Application Matrix

| Rule File | Always Applied | Glob Pattern |
|-----------|:--------------:|:-------------|
| `00-global-architect.mdc` | ✅ | — |
| `10-backend-fastapi.mdc` | ❌ | `backend/**`, `api/**`, `app/**.py` |
| `20-frontend-nextjs.mdc` | ❌ | `frontend/**`, `src/**`, `components/**` |
| `30-database-postgres.mdc` | ❌ | `backend/models/**`, `backend/repositories/**` |
| `40-cache-redis.mdc` | ❌ | `backend/**`, `workers/**`, `cache/**` |
| `50-rag-system.mdc` | ❌ | `ai/**`, `rag/**`, `retrieval/**`, `embeddings/**` |
| `60-agents.mdc` | ❌ | `ai/**`, `agents/**`, `tools/**`, `workflows/**` |
| `70-security.mdc` | ✅ | — |
| `80-testing-quality.mdc` | ✅ | — |
| `90-devops-docker-aws.mdc` | ❌ | `infra/**`, `docker/**`, `.github/**` |
| `99-response-style.mdc` | ✅ | — |

---

## ✅ Contributor Checklist

Before opening a PR, verify:

- [ ] Business logic lives in `services/`, not in routes or schemas
- [ ] DB access goes through the `repositories/` layer only
- [ ] No secrets or API keys hardcoded anywhere in the codebase
- [ ] All inputs are validated via Pydantic schemas or TypeScript types
- [ ] New endpoints have auth/authz checks applied
- [ ] New RAG or agent logic follows the separation rules in rules `50` and `60`
- [ ] Tests added for all non-trivial business logic
- [ ] Migration files created for any DB schema changes
- [ ] Docker and CI/CD configs do not bake in secrets or credentials
- [ ] Structured logging added on all critical paths
- [ ] Docs updated if architecture or API surface has changed

---

## 📖 Docs Reference

| Document | Purpose |
|----------|---------|
| [`docs/PRD.md`](docs/PRD.md) | Product requirements, user roles, core modules |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | High-level system architecture |
| [`docs/API_SPEC.md`](docs/API_SPEC.md) | API contracts and endpoint specifications |
| [`docs/DB_SCHEMA.md`](docs/DB_SCHEMA.md) | Database schema reference |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Deployment guide for Docker/AWS |

---

## 🛠️ How Cursor AI Uses These Rules

1. **Always-applied rules** (`00`, `70`, `80`, `99`) are loaded on **every prompt** automatically — no action needed.
2. **Glob-based rules** are loaded automatically when you work in files matching their patterns — e.g., editing any file under `backend/` loads the FastAPI rules.
3. **Description-based rules** can be fetched by Cursor when you ask about topics matching their descriptions.
4. Rules instruct Cursor to **check `docs/`** before implementing changes, ensuring alignment with the PRD and architecture.

> 💡 **Tip:** If Cursor AI produces code that violates any principle in this guide, reference the specific rule file in your prompt — e.g., *"Follow `.cursor/rules/70-security.mdc` for this endpoint."*
