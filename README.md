# Michael Rupisan

### AI automation developer. I build and run the software my restaurant and pickleball club operate on.

I'm based in the Philippines. I own a restaurant business and organize a pickleball club, and I build the systems both run on — which means my automations get judged on whether they survive a Friday service, not on whether they demo well. Three are live in production right now, with real users and real money moving through them. Everything below is public so you can read the code and the test notes.

**[michaelrupisan.vercel.app](https://michaelrupisan.vercel.app)** · [CV (PDF)](https://michaelrupisan.vercel.app/Michael-Rupisan-Resume.pdf)

---

## Automation & AI

**[AI-Automation](https://github.com/mdrpsn/AI-Automation)**
Production automations for small-business operations, each with a README that says what was tested and what wasn't: n8n workflows (support inbox triage, invoice follow-ups, lead intake), a shift scheduler, and a payroll engine in development.

The support-inbox build reads inbound email, decides whether it's a genuine question, and drafts a reply grounded in the business's own policy documents. If the documents don't cover it, it doesn't answer — it routes to a person. Two real defects surfaced before I shipped it (a file-permission failure and a deprecated model call), both caught by testing against actual email rather than fixtures.

**[Booking & lead triage backend](https://github.com/mdrpsn/plumbing-ai-booking-assistant)**
FastAPI service for local-service businesses: inbound lead triage, booking, and SMS follow-up. 24 tests, verified against a real running server rather than mocked endpoints.

---

## Full-stack

**[Restoflow](https://github.com/mdrpsn/restoflow)** (in development)
A multi-branch POS and inventory system for my restaurant: recipe-based stock deduction, transfers between branches and a warehouse, purchasing, reports, and QR ordering. Next.js, TypeScript, PostgreSQL, Prisma. It has 122 passing tests. The repo here is a public copy with synthetic demo data and screenshots. The production version holds real business data, so it stays private.

**[Got Cha Dink Club loyalty app](https://github.com/mdrpsn/gcdc-loyalty-app)** (live, pilot started October 2026)
Players sign up by email, register for OpenPlay sessions, and submit attendance. Admins approve it, and approved attendance drives rewards and milestones. Django, PostgreSQL, deployed on Render with a scheduled backup job. Changes go through pull requests with a GitHub Actions check.

**[Raffle slot app](https://github.com/mdrpsn/raffle-web-form)** ([live](https://raffleslotform.pages.dev))
Built for the same club and in real use: 61 of 100 numbers paid as of October 12, 2026. Customers pick numbers on a live board, pay by GCash and upload proof, and the organizer approves payments. Static site, Google Apps Script, and a Google Sheet, so hosting costs nothing. I tested the failure cases: double bookings, lost replies on mobile data, and slow cold starts.

---

## How I work

I don't call something done because it stopped throwing errors. I run it, test the edge cases, and write down what broke. Each README says what I verified and what I haven't — so you can tell the difference between what's proven and what's claimed.

---

## Tools

**Automation & AI** — n8n, LLM APIs and tool calling, document-grounded prompting, Google Apps Script
**Languages** — Python, TypeScript, JavaScript, SQL
**Backend** — FastAPI, Django, Flask, REST APIs
**Frontend** — Next.js, React
**Data** — PostgreSQL, Prisma
**Infrastructure** — Docker, GitHub Actions, Cloudflare, Render, Vercel

I use Claude Code / Codex while building.

---

## Contact

Open to mid-level automation and full-stack roles, remote. Happy to do a paid trial task — it tells you more than an interview does.

**michaelrupisan2014@gmail.com**
Philippines (UTC+8)
