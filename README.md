# Events CRM with AI Sales Agent: Case Study

> Proprietary CRM I architected and built for an events company, with its WhatsApp AI sales agent.
> For this client I delivered an ERP and an Android/iOS app in 2025; in 2026 I led the move to an AI-based architecture: this CRM and several smaller AI-built systems.
> **Source code is private.** This repository documents the project; a walkthrough with sanitized demo data is available on request.
> The AI sales agent is documented in depth in [WhatsApp AI Sales Agent](https://github.com/victorsestrem/whatsapp-ai-sales-agent).

**Status:** the CRM is in full use across the company. The WhatsApp AI sales agent built inside it went live in October 2026, first with a person approving every reply, then answering on its own. From the first commit (July 22, 2026) to live WhatsApp traffic inside the CRM (August 24, 2026) took about five weeks.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js_15-000?logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-149ECA?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

## The problem

Sales ran on spreadsheets, a third-party CRM and WhatsApp conversations spread across phones. Leads were lost, there was no single view of the pipeline, and answering the same questions (dates, prices, what is included) took most of the sales team's time.

## What I built

The CRM itself (data model, API, front end and the WhatsApp transport), the infrastructure and CI/CD, and its AI agent layer, with the agent's evals.

- **Omnichannel inbox**: WhatsApp conversations, service queue, quick replies, groups and real-time updates over WebSockets.
- **Sales pipeline**: leads, opportunities, Kanban, tasks, customers and companies.
- **AI sales agent**: an LLM agent that answers customers on WhatsApp using approved company knowledge, with human handoff. It went live in October 2026 with every draft approved by a person, then answered on its own, with an approved-facts base, a swappable provider layer and a spend cap.
- **Lead scoring** (a separate, auditable scoring service from [CRM Backup and Sales Dashboards](https://github.com/victorsestrem/crm-backup-and-sales-dashboards), embedded in the CRM menu) and SDR/closer dashboards.
- **Analytics & reports**, notifications and marketing integrations (Meta).
- **Security**: authentication, role-based permissions (RBAC), permission groups, ACL and full audit logs; PII rules for customer data.
- **Demo kit**: seeded demo environment to show the product without real data.

## AI agent architecture

The agent is split into explicit roles instead of one prompt doing everything:

```mermaid
flowchart LR
  M[Customer message] --> R[Router<br/>deterministic, no model]
  R --> C[Context builder<br/>approved knowledge + conversation]
  C --> D[Doer<br/>LLM drafts the reply]
  D --> V[Reviewer<br/>LLM checks the draft]
  V -->|approve| S[Send]
  V -->|fix once| D
  V -->|escalate| H[Human agent]
```

- **Router** orchestrates the turn deterministically (no model) and enforces policy and approvals.
- **Context** is built from a versioned, published knowledge package, so the model only sees approved company information.
- **Doer** interprets the conversation and drafts one reply; **Reviewer** approves, asks for one correction, or escalates to a human.
- If the reviewer is unavailable, the draft goes to a person instead of being sent.
- The AI can be switched off at any time and the CRM keeps working with human-only messaging.

## System architecture

```mermaid
flowchart TB
  B[Browser] --> N[Nginx]
  N -->|/| FE[Next.js front end]
  N -->|/api| BE[NestJS API]
  FE -->|REST + WebSocket| BE
  BE --> PG[(PostgreSQL)]
  BE --> RD[(Redis)]
  BE --> WA[WhatsApp / Meta APIs]
  BE --> LLM[LLM provider]
```

- **pnpm monorepo**: `apps/web` (Next.js App Router, TanStack Query, React Hook Form + Zod, Tailwind, shadcn/ui), `apps/api` (NestJS, Prisma), shared packages for types, Zod schemas, permissions and UI.
- **Infra**: Docker Compose, Nginx reverse proxy, AWS EC2 target; correlation IDs across requests.
- **Quality**: TypeScript strict, ESLint, conventional commits, CI gates, unit and integration tests.

## Scale

- ~170k lines of TypeScript across apps and packages
- 260+ test files
- 20+ backend domain modules

## My role

Architect and developer of the CRM from its first commit (July 2026): product discovery with the sales team, data modeling (74 data models, 126 migrations), API and front-end development, the WhatsApp transport, the AI sales agent and its evals, security, infrastructure, CI/CD with tag-based deploys, and documentation (architecture decision records, specs and task briefs). I used Claude Code and Cursor daily to move fast while keeping review and tests in place.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
