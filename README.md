# Michael Rupisan

### AI operations & automation builder. I build and run the software my 5-branch restaurant and pickleball club operate on.

I'm based in the Philippines (UTC+8). I own a 5-branch restaurant business with a central commissary (20+ staff) and organize a pickleball club, and I build the systems both run on — which means my automations get judged on whether they survive a Friday service, not on whether they demo well. Everything below is public so you can read the code, architecture, and test/eval notes.

**[michaelrupisan.vercel.app](https://michaelrupisan.vercel.app)** · **[LinkedIn](https://www.linkedin.com/in/aiautomationdev/)**

---

## Flagship System

**[Restoflow](https://github.com/mdrpsn/restoflow)** ([Live Demo](https://restoflow-demo.vercel.app))
A multi-branch restaurant ERP, inventory, and AI operations platform built for my 5-branch food business and central commissary: recipe-based stock deduction, append-only stock ledger with advisory locks, transfers, purchasing, reports, QR ordering, and 122+ automated tests.

- **Custom TypeScript MCP Server (`mcp-server/index.ts`):** Built on `@modelcontextprotocol/sdk` over stdio, exposing **6 typed operational tools** (`get_ceo_overview`, `list_stockout_alerts`, `generate_fair_schedule`, `sync_ceo_updates`, `get_daily_operations_summary`, `get_agent_observability_metrics`) and **2 live resources** over Bearer-authenticated REST APIs.
- **Fair-Rotation Scheduler & 8-Scenario Agent Eval Harness (`src/lib/agentEvals.ts`):** Deterministic labor constraints (zero double-booking, rest-hour turnaround safety, leave/shortage flagging, and a pairwise 2-opt swap pass for Monday AM/PM flips) verified at **8/8 (100%) in `<10ms`** via `npm run evals` and Vitest.
- **Agent Observability Telemetry (`src/lib/agentObservability.ts`):** Non-blocking NDJSON trace logging computing success rate, warnings, and `p50`/`p95` latency at `GET /api/integrations/ceo/metrics`.
- The public repo runs on 100% synthetic demo data; the production version holds real business/staff data so it stays private.

---

## Automation & AI

**[AI-Automation](https://github.com/mdrpsn/AI-Automation)**
Production automations for small-business operations, each with a README that says what was tested and what wasn't: n8n workflows (support inbox triage, invoice follow-ups, lead intake), a shift scheduler, and a payroll engine in development.

The support-inbox build reads inbound email, decides whether it's a genuine question, and drafts a reply grounded in the business's own policy documents. If the documents don't cover it, it doesn't answer — it routes to a person. Two real defects surfaced before shipping (a file-permission failure and a deprecated model call), both caught by testing against actual email rather than fixtures.

**[Booking & lead triage backend](https://github.com/mdrpsn/plumbing-ai-booking-assistant)**
FastAPI service for local-service businesses: inbound lead triage, booking, and SMS follow-up. 24 tests, verified against a real running server rather than mocked endpoints.

---

## Web Apps

**[Raffle slot app](https://github.com/mdrpsn/raffle-web-form)** ([Live](https://raffleslotform.pages.dev))
Built for the pickleball club and in real use. Customers pick numbers on a live 1–100 board, pay by GCash and upload proof, and the organizer approves payments from a PIN admin screen. Static site, Google Apps Script, and Google Sheets, so hosting costs nothing. Tested failure cases: double bookings (script locks), retried mobile submissions (idempotent claim tokens), and cold starts.

**[Got Cha Dink Club loyalty app](https://github.com/mdrpsn/gcdc-loyalty-app)** (live)
Players sign up by email, register for OpenPlay sessions, and submit attendance. Admins approve attendance to drive rewards and milestones. Django, PostgreSQL, deployed on Render with scheduled backups and GitHub Actions CI.

**[Portfolio Source](https://github.com/mdrpsn/mike-rupisan-portfolio)** ([Live](https://michaelrupisan.vercel.app))
Next.js 16 + Tailwind v4 editorial portfolio showcasing Restoflow and shipped automation systems, with a zero-flash dark/light theme and mobile-first Swiss grid.

---

## How I work

I don't call something done because it stopped throwing errors. I run it, test the edge cases, write evals for what broke, and document what's verified versus what isn't.

---

## Tools

- **Agents, MCP & Automation** — Model Context Protocol (`@modelcontextprotocol/sdk`), Agent Evals & Observability, n8n, LLM APIs & tool calling, document-grounded prompting, Google Apps Script, Playwright
- **Languages** — TypeScript, Python, JavaScript, SQL
- **Backend & Data** — Next.js, FastAPI, Django, PostgreSQL, Prisma, REST APIs & Webhooks
- **Infrastructure** — Docker, GitHub Actions, Vercel, Cloudflare, Render

I build AI-natively with Claude Code / Antigravity / Codex and verify every system end to end.

---

## Contact

Open to remote **AI-Native Growth Operator**, **AI Operations / Automation Engineer**, and **Workflow Systems** roles. Happy to do a paid trial task — it tells you more than an interview does.

**michaelrupisan2014@gmail.com** · **[LinkedIn](https://www.linkedin.com/in/aiautomationdev/)**
Philippines (UTC+8)
