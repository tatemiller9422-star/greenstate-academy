# GreenState Academy 🌿

**Washington State AI-Powered Budtender & Cannabis Consultant Training Platform**

---

## What's Inside

| Section | Description |
|---|---|
| WA Legal Guide | RCW 69.50 overview, licensing, compliance, penalties |
| Medical Program | RCW 69.51A, MCAD patients, tax exemptions |
| AI Strain Library | Search any strain → live Claude-generated profile |
| Terpene Deep-Dive | 8 terpenes with effects, sources, strains |
| Concentrates | 12 types + AI explanations + extraction methods |
| Endocannabinoid System | CB1 & CB2 receptor science |
| Consumption Methods | 6 methods with onset/duration/bioavailability |
| Customer Scenarios | 6 AI role-play scenarios with grading |
| Knowledge Quiz | 10-question certification prep |
| Become a Consultant | 6-step pathway from worker permit to medical consultant |
| AI Study Assistant | Full Claude-powered Q&A assistant |

---

## Local Development

### 1. Prerequisites

- **Node.js 18+** — download at https://nodejs.org
- **An Anthropic API key** — get one at https://console.anthropic.com

### 2. Clone / Download the project

```bash
# If using git:
git clone https://github.com/YOUR_USERNAME/greenstate-academy.git
cd greenstate-academy

# Or just copy this folder and cd into it
```

### 3. Install dependencies

```bash
npm install
```

### 4. Add your API key

```bash
cp .env.example .env.local
```

Then open `.env.local` and replace `sk-ant-YOUR_KEY_HERE` with your real key:

```
ANTHROPIC_API_KEY=sk-ant-api03-...
```

> ⚠️ Never commit `.env.local` to git. It's already in `.gitignore`.

### 5. Run the dev server

```bash
npm run dev
```

Open http://localhost:3000 — the app is running.

---

## How the API Key Security Works

In the Claude.ai preview version, API calls were made directly from the browser — meaning the API key was technically exposed. This production version fixes that:

```
Browser (React)
    ↓  fetch("/api/claude", { messages })   ← no key here
Next.js Server (/app/api/claude/route.js)
    ↓  Anthropic SDK (process.env.ANTHROPIC_API_KEY)  ← key lives here only
Anthropic API
```

- The key is stored in `.env.local` — a server-only file
- The browser never sees the key — it only calls `/api/claude` and `/api/scenario`
- Scenario system prompts are defined server-side in `/app/api/scenario/route.js`, so users cannot inject custom prompts

---

## Deploy to Vercel (Recommended — Free Tier Available)

Vercel is the easiest way to deploy a Next.js app publicly.

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/greenstate-academy.git
git push -u origin main
```

### Step 2 — Import on Vercel

1. Go to https://vercel.com and sign up (free)
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Vercel auto-detects Next.js — no config needed

### Step 3 — Add your environment variable

In the Vercel project settings, go to **Settings → Environment Variables** and add:

| Name | Value |
|---|---|
| `ANTHROPIC_API_KEY` | `sk-ant-api03-...` |

### Step 4 — Deploy

Click **Deploy**. In ~60 seconds you'll have a live URL like `https://greenstate-academy.vercel.app`.

Every `git push` to `main` will auto-redeploy.

---

## Deploy to Netlify (Alternative)

```bash
npm run build
# Then drag the .next folder into https://app.netlify.com/drop
```

Or connect via GitHub the same way as Vercel.
Add `ANTHROPIC_API_KEY` under **Site Settings → Environment Variables**.

---

## Project Structure

```
greenstate-academy/
├── app/
│   ├── api/
│   │   ├── claude/
│   │   │   └── route.js        ← General Claude API route (secure)
│   │   └── scenario/
│   │       └── route.js        ← Scenario role-play route (server-controlled prompts)
│   ├── layout.js               ← Next.js root layout
│   └── page.js                 ← Entry point → renders App component
├── components/
│   └── App.jsx                 ← Full application UI (all 12 sections)
├── lib/
│   └── api.js                  ← Client-side fetch helpers (callClaude, callScenario)
├── .env.local                  ← Your API key (never commit this)
├── .env.example                ← Template to share with team
├── .gitignore
├── next.config.js
└── package.json
```

---

## Customization

### Add a new scenario
In `app/api/scenario/route.js`, add a new entry to `SCENARIO_SYSTEMS`:
```js
my_scenario: `You are a customer who... [describe the character]. After 6 exchanges, grade the budtender.`
```
Then add the card to the `SCENARIOS` array in `components/App.jsx`.

### Add quiz questions
Add objects to the `QUIZ` array in `components/App.jsx`:
```js
{ q: "Question text?", opts: ["A","B","C","D"], correct: 0, feedback: "Explanation..." }
```

### Change the AI model
In `app/api/claude/route.js` and `app/api/scenario/route.js`, change:
```js
model: "claude-sonnet-4-6"
// to:
model: "claude-opus-4-6"  // more capable, higher cost
model: "claude-haiku-4-5-20251001"  // faster, lower cost
```

---

## Rate Limiting

The API routes include basic in-memory rate limiting (20 requests/minute per IP).
For production with real users, replace with Redis-based rate limiting using [Upstash](https://upstash.com):

```bash
npm install @upstash/ratelimit @upstash/redis
```

---

## License

MIT — use freely for educational and commercial purposes.
