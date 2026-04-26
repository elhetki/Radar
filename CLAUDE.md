# CLAUDE.md — Radar Project Context

## What This Is
**Radar** — an AI-powered group message monitor for WhatsApp and Discord.

Connects to group chats, listens to all messages, fires keyword-based Telegram alerts, stores everything, and generates daily AI summaries. Built for people in high-volume group chats (watch dealers, traders, collectors) who need to catch specific deals without reading everything.

## Owner
**Mahmud** (Tony) — Hamburg, Germany. Building this for himself + watch dealer use case first, then as a general tool.

## Core Use Case
Watch dealer in 10+ WhatsApp groups. Looking for specific watches (Daytona, Nautilus, etc.). Gets pinged on Telegram when a match appears. Misses nothing, reads nothing unnecessary.

## Architecture

### `/listener` — The Connectors
**WhatsApp (priority 1):**
- Uses **Baileys** (`@whiskeysockets/baileys`) — unofficial WhatsApp Web API
- Connects via QR scan (one-time). Session saved so it reconnects automatically.
- ⚠️ Must use a secondary WhatsApp number — not Mahmud's main. Account ban risk if Meta detects it.
- Listens to all groups the number is in
- On each message: extract sender, group, text, timestamp → store + check keywords

**Discord (priority 2):**
- Uses **Discord.js** — official bot API, no risk
- Bot invited to servers, reads channels it has access to
- Same pipeline: store + check keywords

### `/backend` — API + Storage
Supabase (new project — not shared with other apps):
```sql
messages (id, platform, group_id, group_name, sender, text, timestamp, created_at)
keywords (id, word, platforms[], active, created_at)
alerts (id, message_id, keyword_id, sent_at)
groups (id, platform, group_id, group_name, active, created_at)
```
- RLS enabled on all tables
- API endpoints: receive messages from listener, check keywords, store alerts

### `/bot` — Telegram Alerts
- When keyword match: send Telegram message to Mahmud (chat ID: 6670320636)
- Format: "🔔 [GROUP NAME]\n[SENDER]: [MESSAGE]\nKeyword: [WORD]"
- Quick reply buttons: "Save" / "Ignore" / "Reply"
- Bot token stored in secrets

### `/dashboard` — Web UI
- React + TypeScript + Tailwind + Vite
- Pages: Message History, Keyword Config, Group Manager, Alert Log, Daily Summary
- Search + filter by group / keyword / date / platform
- Deploy on Vercel

## Data Model (Supabase)
```sql
-- messages
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
platform    text NOT NULL  -- 'whatsapp' | 'discord'
group_id    text NOT NULL  -- platform-specific group ID
group_name  text
sender      text
text        text
timestamp   timestamptz
created_at  timestamptz DEFAULT now()

-- keywords
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
word        text NOT NULL
platforms   text[]  -- ['whatsapp', 'discord'] or specific
active      boolean DEFAULT true
created_at  timestamptz DEFAULT now()

-- alerts
id          uuid PRIMARY KEY DEFAULT gen_random_uuid()
message_id  uuid REFERENCES messages(id)
keyword_id  uuid REFERENCES keywords(id)
sent_at     timestamptz DEFAULT now()
```

## Environment Variables
```
# WhatsApp
WA_SESSION_PATH=./sessions/whatsapp

# Discord
DISCORD_BOT_TOKEN=

# Supabase (Radar's own project)
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Telegram alerts
TELEGRAM_BOT_TOKEN=
TELEGRAM_CHAT_ID=6670320636

# AI summaries
OPENROUTER_API_KEY=  # same key as other projects, in .env.secrets on VPS
```

## Build Order
1. WhatsApp listener (Baileys) — connect, receive messages, log to console
2. Supabase schema + storage
3. Keyword matching + Telegram alert
4. Dashboard MVP (message history + keyword config)
5. Discord listener
6. AI daily summary

## Key Decisions
- **WhatsApp first** — that's where the watch deals happen
- **Secondary number only** — never use Mahmud's main WhatsApp
- **Telegram for alerts** — Mahmud already lives there, no new app needed
- **Facebook Groups = skip for now** — Meta killed all API access, not worth the effort

## VPS Workspace
Full context at `/root/.openclaw/workspace/`
- `MEMORY.md` — long-term memory + active projects
- `SOUL.md` — Jarvis personality + rules
- `ACTIVE-TASKS.md` — task queue
- `.env.secrets` — all credentials

## Status
🟡 Planning — created 2026-04-26
Next: scaffold Baileys listener, scan QR, confirm messages flowing
