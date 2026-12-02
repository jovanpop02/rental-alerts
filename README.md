# Rental Alerts

A personal tool that watches rental listings for studios and one-bedroom flats in
Ljubljana and Kranj, filters them by my criteria and sends every new match to
Telegram within minutes.

> **Status:** in development — the backend runs on a schedule; the web interface is not published yet.
> **Source code is private.**

<img src="docs/telegram.png" alt="Example Telegram notifications" width="380">

*Example notifications in the bot's real message format. The listings shown are fictional.*

## What it does

- **Collects listings** from several Slovenian property portals and from e-mail alerts.
- **Filters** by price including costs, size, location and other criteria.
- **Telegram notifications** with buttons to mark a listing as contacted or not interesting.
- **Reminders and a weekly summary** for listings that need follow-up.

## My role

Sole developer: data model, scheduled jobs, portal adapters, notifications and the web app.

## Tech stack

| Area | Technology |
| --- | --- |
| Backend | Supabase: PostgreSQL with Row Level Security, Edge Functions (Deno, TypeScript), pg_cron |
| Frontend | React, Vite, TypeScript, Tailwind CSS v4, PWA |
| Notifications | Telegram bot |
| Tests | Vitest |
