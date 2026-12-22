# Cubicle — Project Overview & Roadmap
**Demo Target:** Monday, December 28, 2026 (presented on mobile)  
**Built With:** Claude Code (laptop) → Deployed on Vercel (phone PWA)

---

## 1. What Is Cubicle?
**Cubicle** is a mobile-first, collaborative AI workspace built for non-technical HR teams. It combines the power of a coding/automation agent with a social, multiplayer experience—while completely hiding project folders, Git, raw code, and developer jargon behind the scenes.

Instead of asking HR teammates to interact with files or terminals, Cubicle lets them:
- Build interactive HR dashboards and automations using natural language or **tap-to-speak voice input**.
- Collaborate in shared chat rooms with **user profiles** and **`@mentions`**.
- Pull real structured data from a labeled **Gmail inbox** (`HR-JD-Demo`), including `.pdf` and `.docx` attachments.
- Ask policy and process questions backed by **basic RAG** over internal HR documentation.

---

## 2. Sample Team (Demo Account Switcher)
For the demo, a quick **Account Switcher** lets you jump seamlessly between teammates on one phone without a login wall:
- **You** — HR Automation Lead (`HR Ops`)
- **Carla** — Talent Partner (`Talent Dev & Culture`)
- **Steven** — People Analytics Lead (`Benefits`)

---

## 3. Core 6-Beat Demo Story
1. **Voice Prompt (You):** Tap the mic button and say, *"Build an onboarding tracker dashboard and ping @Carla for review."* Cubicle streams an interactive dashboard and sends Carla a live ping badge.
2. **Profile Switch (Carla):** Switch to Carla's profile, tap the ping notification into the shared project chat, and toggle **Agent Mode** on.
3. **JD Extension Request (Carla):** Ask via voice or text, *"Could you add a section in that dashboard with all of the new job descriptions we received this week, and it should update every week."*
4. **Simplified Backend Magic:** Animated status pills show *Checking HR inbox* → *Reading job description attachments* → *Updating dashboard*. No code or JSON is exposed. The **New Job Descriptions This Week** cards append directly onto the dashboard.
5. **Simulated Automation Prompt:** The agent replies, *"I added those job descriptions. What day and time should I trigger this automation?"* and renders tappable day/time chips (`Mon 9:00 AM`, `Fri 4:00 PM`, or custom).
6. **Activation Screen & RAG Flex:** Carla confirms Monday at 9:00 AM → an animated **Activation Screen** launches (*Weekly Sync Active*). Wrap up with one quick policy question answered via Supabase `pgvector` RAG with clickable source chips.

---

## 4. Tech Stack Summary

| Layer | Demo Stack | Long-Term Production Path |
| :--- | :--- | :--- |
| **Framework & Hosting** | Next.js 16.5 (App Router, TS) on Vercel | Internal VPC / Azure Container Apps / Vercel Enterprise |
| **UI & Animations** | Tailwind CSS v4, `shadcn/ui` (Recharts), Motion (`motion/react`) | Same UI layer wrapped in company design system |
| **AI & Model** | Vercel AI SDK 7.x + Claude Sonnet 5.6 (`claude-sonnet-5-6`) | Managed enterprise endpoint (Foundry / Bedrock / Vertex) |
| **Generative UI** | `@json-render/core`, `@json-render/react`, `@json-render/shadcn` | `@json-render` + sandboxed microVMs (E2B / Vercel Sandbox) |
| **DB, Realtime & RAG** | Supabase (Postgres, `pgvector`, Realtime) + Voyage AI `voyage-4` | Microsoft Entra ID SSO + security-trimmed SharePoint/Graph |
| **Speech-to-Text** | `MediaRecorder` → `/api/transcribe` → Groq `whisper-large-v3-turbo` | Same pattern or enterprise STT endpoint |
| **Gmail & Parsing** | `googleapis` (`label:HR-JD-Demo`), `unpdf`, `mammoth` | Delegated Microsoft Graph / approved Power Automate flows |

---

## 5. Build Schedule (Dec 22 – Dec 28)

| Day | Date | Focus |
| :--- | :--- | :--- |
| **Day 1** | Tue, Dec 22 | Scaffold Next.js/Tailwind v4/Motion, `CLAUDE.md`, Supabase schema + `pgvector`, Gmail `HR-JD-Demo` label + OAuth token, deploy blank shell |
| **Day 2** | Wed, Dec 23 | Profiles & Account Switcher (**You / Carla / Steven**), Realtime chat + `@mention` pings, tap-to-speak mic button (`MediaRecorder` → Groq Whisper) |
| **Day 3** | Thu, Dec 24 | AI SDK 7 `/api/chat` + **Agent Mode** toggle + seeded HR Knowledge Base RAG (`pgvector` + source chips) |
| **Buffer** | Fri, Dec 25 | Christmas Day — Planned off |
| **Day 4** | Sat, Dec 26 | Gmail JD extractor (`unpdf` / `mammoth`) + `@json-render` HR catalog + appending `JobDescriptionsSection` to dashboard |
| **Day 5** | Sun, Dec 27 | `SchedulePromptCard` + animated **Activation Screen**, **full visual design & animation polish**, refresh Gmail token, phone PWA dry runs |
| **Demo** | Mon, Dec 28 | Final 5-minute check & live mobile presentation |

---

## 6. Long-Term Feasibility
Building Cubicle as a real internal company platform is completely feasible. The main enterprise engineering work after the demo is:
- **Security trimming & permissions:** Integrating Microsoft Entra ID SSO and enforcing user-delegated access so restricted Payroll or Employee Relations data is never leaked into a shared room.
- **Safe execution:** Moving from simulated automations to approved Power Automate / n8n webhooks and using Firecracker microVMs (like E2B) if users ever generate custom scripts.
- **Governance:** Routing model calls through an enterprise-approved cloud endpoint with human-in-the-loop approvals and audit logging.