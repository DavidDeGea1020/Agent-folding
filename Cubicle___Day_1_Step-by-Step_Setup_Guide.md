# Cubicle — Day 1 Step-by-Step Setup Guide
**Date:** Tuesday, December 22, 2026  
**Goal:** Scaffold the Next.js app, configure Supabase (Postgres + `pgvector` + Realtime), set up Gmail OAuth prep for the `HR-JD-Demo` label, and deploy a blank mobile shell to Vercel to confirm it loads on your phone.

---

## Step 1: Scaffold the Project & Install Dependencies
Open your terminal inside your projects folder and run:

```bash
# 1. Scaffold Next.js (App Router, TypeScript, Tailwind CSS v4, src/ directory)
npx create-next-app@latest cubicle --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd cubicle

# 2. UI, Motion animations, icons, charts, and Tailwind v4 animation utilities
npm install motion lucide-react recharts tw-animate-css clsx tailwind-merge

# 3. Vercel AI SDK 7.x, Anthropic provider, and Zod v4
npm install ai @ai-sdk/anthropic @ai-sdk/react zod@^4

# 4. Constrained generative UI (json-render)
npm install @json-render/core @json-render/react @json-render/shadcn

# 5. Supabase client + SSR helpers
npm install @supabase/supabase-js @supabase/ssr

# 6. Gmail API (read-only) + serverless PDF/DOCX extraction
npm install googleapis unpdf mammoth

# 7. Dev helpers for running TypeScript seed and OAuth token scripts
npm install -D tsx dotenv
```

Then initialize `shadcn/ui`, add your mobile-first components, and install the Motion agent skill so Claude Code uses current `motion/react` syntax:

```bash
npx shadcn@latest init
npx shadcn@latest add button card badge avatar input textarea drawer sheet tabs scroll-area dialog switch separator skeleton chart
npx motion-ai
```

**Quick verification:** Open `package.json` and confirm `ai` is on `7.x`, `zod` is on `4.x`, and `tailwindcss` is on `4.x`.

---

## Step 2: Create `CLAUDE.md`
Save `CLAUDE.md` at the root of `cubicle/` with the following updates applied:
- **App Name:** `Cubicle`
- **Sample Users:** **You** (HR Automation Lead, HR Ops), **Carla** (Talent Partner, Talent Dev & Culture), and **Steven** (People Analytics Lead, Benefits).
- **Demo Flow Update:** Update `@Maya` references to **`@Carla`**.
- **Design & Version Guardrails:**
  - Next.js 16.5 (App Router, TypeScript, `src/`).
  - Tailwind CSS v4 (`@import "tailwindcss"` and `@theme` in `src/app/globals.css`). No `tailwind.config.js`.
  - Animations via `motion` package, importing from `motion/react` (never `framer-motion`).
  - Vercel AI SDK 7.x (`instructions`, `stopWhen: isStepCount(n)`).
  - Model: `claude-sonnet-5-6`.
  - Speech-to-Text: `MediaRecorder` → `/api/transcribe` → Groq `whisper-large-v3-turbo`.
  - Gmail query locked to `label:HR-JD-Demo`.
  - Hide all code, raw JSON, Git, and folder trees from the main UI.

---

## Step 3: Set Up Supabase & Run `supabase/schema.sql`
1. Create a new free-tier Supabase project named **Cubicle Demo**.
2. Go to **SQL Editor → New query**, paste your `supabase/schema.sql` (with `pgvector` enabled), and run it.
3. Update the seeded `profiles` rows in `schema.sql` to use your three sample users:
   - **You** (`eric` / your handle) — `HR Automation Lead`, `HR Ops`
   - **Carla** (`carla`) — `Talent Partner`, `Talent Dev & Culture`
   - **Steven** (`steven`) — `People Analytics Lead`, `Benefits`
4. Verify in **Table Editor** that `profiles` has 3 rows, `rooms` has 3 rooms (`hr-ops-hub`, `onboarding-tracker`, `benefits-qa`), and `job_descriptions` has the 3 cached fallback rows.

---

## Step 4: Configure `.env.local`
Create `.env.local` at the root of `cubicle/` (confirm it is in `.gitignore`) and fill in your Supabase keys first:

```env
# Public (safe in browser)
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_or_publishable_key

# Server-only
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-sonnet-5-6
GROQ_API_KEY=gsk_...
GROQ_WHISPER_MODEL=whisper-large-v3-turbo
VOYAGE_API_KEY=pa-...
VOYAGE_EMBEDDING_MODEL=voyage-4

# Gmail Read-Only Demo Label
GOOGLE_CLIENT_ID=your_oauth_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_oauth_client_secret
GOOGLE_REDIRECT_URI=http://localhost:3000/api/auth/google/callback
GOOGLE_REFRESH_TOKEN=your_refresh_token
GMAIL_DEMO_LABEL=HR-JD-Demo

# Demo Controls
DEMO_MODE=true
ENABLE_JD_CACHE_FALLBACK=true
```

---

## Step 5: Add the Day 1 Starter Files
Create these four files from our chat:
1. `src/lib/supabase/client.ts` — Browser client for SELECT queries and Realtime.
2. `src/lib/supabase/server.ts` — Server-only admin client (`SUPABASE_SERVICE_ROLE_KEY`).
3. `src/app/manifest.ts` — Update `name` and `short_name` to **`Cubicle`**, and add `icon-192.png`, `icon-512.png`, and `icon-512-maskable.png` inside `public/icons/`.
4. `scripts/get-google-token.ts` — One-time local OAuth script to mint `GOOGLE_REFRESH_TOKEN`.

---

## Step 6: Prep Gmail & Mint Your OAuth Token
1. In your Gmail inbox, create a label named **`HR-JD-Demo`**.
2. Drop 3 to 5 fake job description request emails with small `.pdf` or `.docx` attachments (under ~1 MB each) into `HR-JD-Demo`.
3. In **Google Cloud Console**:
   - Enable the **Gmail API**.
   - Configure the **OAuth consent screen** in **Testing** mode and add your Gmail address as a **Test User**.
   - Create an **OAuth 2.0 Client ID (Web application)** and add `http://localhost:3000/api/auth/google/callback` under **Authorized redirect URIs**.
   - Copy `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` into `.env.local`.
4. Stop `npm run dev` temporarily if it is using port `3000`, then run:
   ```bash
   npx tsx scripts/get-google-token.ts
   ```
5. Approve read-only access in the browser, copy the printed `GOOGLE_REFRESH_TOKEN` into `.env.local` (and Vercel later), and confirm the terminal verifies the message count in `HR-JD-Demo`.

*(Reminder: Google Cloud Testing-mode refresh tokens expire after 7 days. Re-run `get-google-token.ts` on **Sunday, Dec 27** so it stays fresh through Monday's demo.)*

---

## Step 7: Deploy Blank Shell to Vercel & Check on Phone
1. Push your `cubicle/` repo to a private GitHub repository.
2. Import it into **Vercel**, mirror your `.env.local` values into **Project Settings → Environment Variables**, and deploy.
3. Open the Vercel HTTPS URL on your phone and tap **Add to Home Screen** to verify Cubicle opens full screen as a standalone web app.

---

## Day 1 Sign-Off Checklist
- [ ] `cubicle/` scaffolded with Next.js, Tailwind v4, shadcn/ui, AI SDK 7, Motion, and `@json-render`
- [ ] `CLAUDE.md` saved with **Cubicle** and **You / Carla / Steven**
- [ ] `supabase/schema.sql` executed and seed rows verified
- [ ] `.env.local` created with Supabase and Google OAuth keys
- [ ] Starter files (`client.ts`, `server.ts`, `manifest.ts`, `get-google-token.ts`) added
- [ ] `HR-JD-Demo` label created with 3–5 fake JD emails + `GOOGLE_REFRESH_TOKEN` verified
- [ ] Blank shell deployed to Vercel and tested on phone