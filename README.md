# Michael Rupisan

### Full-stack developer. I build and run software for my restaurant and a pickleball club.

I'm based in the Philippines. I own a restaurant business and organize a pickleball club, and I build the tools both run on. I don't have paid client work yet, so everything below is my own work, public so you can read the code and the test notes.

---

## What I've built

**[Got Cha Dink Club loyalty app](https://github.com/mdrpsn/gcdc-loyalty-app)** (live, pilot started October 2026)
Players sign up by email, register for OpenPlay sessions, and submit attendance. Admins approve it, and approved attendance drives rewards and milestones. Django, PostgreSQL, deployed on Render with a scheduled backup job. Recent changes go through pull requests with a GitHub Actions check.

**[Raffle slot app](https://github.com/mdrpsn/raffle-web-form)** ([live](https://raffleslotform.pages.dev))
Built for the same club and in real use: 61 of 100 numbers paid as of October 12, 2026. Customers pick numbers on a live board, pay by GCash and upload proof, and the organizer approves payments. Static site, Google Apps Script, and a Google Sheet, so hosting costs nothing. I tested the failure cases: double bookings, lost replies on mobile data, and slow cold starts.

**[Restoflow](https://github.com/mdrpsn/restoflow)** (in development)
A multi-branch POS and inventory system for my restaurant: recipe-based stock deduction, transfers between branches and a warehouse, purchasing, reports, and QR ordering. Next.js, TypeScript, PostgreSQL, Prisma. It has 122 passing tests. The repo here is a public copy with synthetic demo data and screenshots. The production version holds real business data, so it stays private.

**[AI-Automation](https://github.com/mdrpsn/AI-Automation)**
Smaller builds, each with a README that says what was tested and what wasn't: n8n workflows (support inbox, invoice follow-ups, lead intake), a shift scheduler, and a payroll engine in development. Also a [booking backend](https://github.com/mdrpsn/plumbing-ai-booking-assistant) in FastAPI with 24 tests.

---

## How I work

I don't call something done because it stopped throwing errors. I run it, test the edge cases, and write down what broke. Each README says what I verified and what I haven't.

---

## Tools

TypeScript, Next.js, React, Python, Django, FastAPI, PostgreSQL, Prisma, n8n, Google Apps Script, Docker, GitHub Actions, Cloudflare. I use Claude Code while building, and I can explain the code in my repos.

---

## Contact

Looking for junior to mid-level full-stack or automation roles. Happy to do a paid trial task.

**michaelrupisan2014@gmail.com**
Philippines (UTC+8)
