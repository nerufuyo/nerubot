<img src=".github/banner.jpg" alt="NeruBot, a Discord bot in Rust, answering a /roast command in Indonesian" width="100%">

# NeruBot

> **you:** /roast
>
> **NeruBot:** Kalau kamu jadi presiden, negara ini bakal rame... tapi bukan karena prestasi.

There are ten of those in `src/commands/roast.rs`. When it isn't insulting your friends, NeruBot is a normal Discord bot written in Rust: it chats through DeepSeek, moderates the server and keeps count of who talks.

## What you can type

| Command | What happens |
|---|---|
| `/chat` | It answers in Indonesian or English and remembers the last 20 messages per user and server |
| `/chat-reset` | It forgets them |
| `/roast` | See above. Aim it at yourself or someone else |
| `/kick` `/ban` `/timeout` `/warn` `/purge` | Moderation, saved to the database |
| `/stats` `/profile` | The server's numbers, or one member's |
| `/reminder` | The next Indonesian holidays, plus sahoor and berbuka times during Ramadan |
| `/poll` | Two to five options, voted on with reactions |
| `/coinflip` `/8ball` `/meme` `/dad-joke` | What they say |
| `/calc` | Not working yet: it repeats your sum back to you |

## Waking it up

It needs Rust, PostgreSQL and Redis, and won't start without the last two. In the Discord developer portal, turn on the Message Content and Server Members intents. Then fill a `.env`:

- `DISCORD_TOKEN`, `DATABASE_URL` and `REDIS_URL`, all needed
- `DEEPSEEK_API_KEY` for `/chat`
- `DEEPSEEK_BASE_URL`, `LOG_LEVEL`, `SKIP_MIGRATIONS` if you want them
- `LARK_APP_ID`, `LARK_APP_SECRET`, `LARK_VERIFICATION_TOKEN`, `LARK_ALLOWED_CHAT_IDS` only for Lark

```sh
cargo run --release
```

Migrations run on startup. `docker compose up -d --build` works too, but `docker-compose.yml` sets its own `DATABASE_URL` and `REDIS_URL` for services on the host, so change those first.

## The other door

Port 8082 serves a dashboard for reminders (`/dashboard`), a JSON API (`/api/admin/...`) and a small Lark bot (`/api/lark/webhook`) that can `/roast` and `/reminder`, while its `/chat` and `/stats` are placeholders. That port is meant for your own network. Keep it behind a firewall or a proxy with its own login.

Two things to know about reminders: the ones made in the dashboard are stored but nothing sends them, and holidays that move each year (Nyepi, Idul Adha and others) are fixed dates in `src/utils/reminder.rs`.

Made with Serenity, Axum, SQLx and Tokio. MIT licensed.
