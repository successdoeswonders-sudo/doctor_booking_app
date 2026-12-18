# Clinic Booking App

## What it is
- Patients book appointment slots from their phone.
- Staff see today's queue.

## Stack
- Next.js (frontend + server code)
- Supabase (Postgres database + auth)
- Vercel (hosting)

## Rules

### 1. No double booking, enforced in the database
- Two patients must never hold the same slot.
- The database must make this impossible (a constraint), not the screen or the API code.
- Screen checks are only for friendly messages. Never rely on them for correctness.
- When the database rejects a booking, show the patient a clear "slot just taken, pick another" message.

### 2. Mobile first
- Design for a phone screen first, then scale up to tablet and desktop.
- Buttons and tap targets: at least 48x48 px.
- Body text: at least 16 px. High contrast, readable in bright light.
- One main action per screen. No hover-only features.

### 3. Secrets stay in .env
- Never put passwords, keys, tokens or API secrets in code, comments, docs or commits.
- All secrets go in `.env.local` (local) and Vercel environment variables (deployed).
- `.env*` files are git-ignored. Keep a `.env.example` with variable names only, no values.
- Only the Supabase URL and anon key may use the `NEXT_PUBLIC_` prefix. The service role key is server-only.

## How we work

### 4. Plan first, then wait for "yes"
- Before building any feature, show a short plan: what changes, which files, how to test it.
- Do not write code until the user replies "yes".

### 5. Trade-offs in one line
- Before committing to any technical choice (library, table design, auth method, etc.),
  state the trade-off in one line, e.g.
  "Choice: X. Gain: ... Cost: ..."
