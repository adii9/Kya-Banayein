# Kya Banayein?

*"What should we cook?"* A household meal planner for Indian kitchens. It reads your pantry, follows your family's rules, suggests realistic meals for each slot, lets the family vote, and tells you what to buy: weekly for fresh food, monthly for staples.

**Live:** https://kya-banayein-theta.vercel.app

## Features

- **Pantry-aware suggestions** for breakfast, lunch and dinner, honouring household rules (pure veg, dislikes, number of people, dishes per meal)
- **Inventory that updates itself**: confirming a meal deducts its ingredients; editable stock with reorder thresholds
- **Weekly and monthly reorder lists** built from what's running low
- **Shared households**: Google sign-in, join by code, everyone sees the same kitchen
- **Family voting**: share a link on WhatsApp; family members vote on tonight's options without signing in
- **Day planner**: plan each slot, override dishes manually, keep a meal history
- **Chat and voice commands**: voice input in 10 Indian locales; the command parser understands Hindi, Tamil, Telugu, Kannada, Bengali and English, e.g. *"पनीर नहीं चाहिए"* (no paneer), *"मुझे 3 सुझाव दो"* (show 3 suggestions), *"add 2 kg rice"*
- **Installable PWA**

## Architecture

```
React 19 + TypeScript (Vite PWA)
 ├─ mealEngine.ts   recommendation, ingredient resolution, stock deduction, reorder lists (pure functions)
 ├─ chatBot.ts      multilingual intent parser → typed ChatIntent (preference / inventory / plan / feed)
 ├─ voting.ts       poll and vote logic, WhatsApp share links
 └─ api.ts          Supabase data access
        │
        ▼
Supabase Postgres + Auth (Google OAuth)
 ├─ 15 SQL migrations: households, inventory, meal plans, history, polls, votes
 ├─ Row-level security enabled on all 11 tables
 └─ SECURITY DEFINER RPCs for the anonymous voter flow
```

### Design notes

- **The chat assistant is rule-based, not an LLM.** Script detection plus keyword tables map each message to a typed intent. It costs nothing per message, responds instantly, works with patchy connectivity, and never acts on an intent it didn't recognise. The typed `ChatIntent` interface is where an LLM-based parser could slot in later without touching the rest of the app.
- **Business logic is kept pure and tested.** Recommendation, stock deduction, voting and the chat parser have no I/O and are covered by unit tests (`npm test`).
- **Anonymous voting without opening the database.** Voters without an account go through narrow `SECURITY DEFINER` functions instead of broad anonymous RLS policies (migration `0017`).

## Run

```bash
npm install
cp .env.example .env    # Supabase URL and anon key
npm run dev
```

Apply the schema with the Supabase CLI: `supabase db push`.

## Test, lint and build

```bash
npm test
npm run lint
npm run build
```
