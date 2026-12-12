---
title: "daybot"
description: "A personal morning assistant in Telegram that runs on your own Cloudflare account for free: yesterday's GitHub work, the LeetCode daily, today's meetings and reminders in one message."
date: "2026-12-06"
techStack: ["TypeScript", "Cloudflare Workers", "D1", "Telegram Bot API"]
sourceLink: "https://github.com/Shanki200801/daybot"
---

## The problem

I start the day by opening five tabs to remember what I did yesterday, what is on my calendar, and which chores I keep forgetting. I wanted all of it in one message that arrives before I sit down, from a bot I own and don't have to host.

## What it does

- **One morning message** (05:45 by default) with yesterday's work on my work and personal GitHub accounts, the LeetCode daily with a button to open it, and today's meetings merged from several Google accounts and iCal links, with Join buttons.
- **Meeting pings** 10 minutes before each event.
- **Reminders that nag:** B12 every four days with a "Taken ✓" button, repeated until tapped.
- **Quick notes:** any other text I send goes to my [board](/projects/board), which sorts it onto the right list.
- **Commands:** `/digest`, `/lc`, `/today`, `/b12`, `/board`, `/inbox`, `/help`.

### Implementation details

- Everything is a module behind a small contract, so adding a new section to the digest means adding one file.
- Chat goes through the transport-neutral [tgnotify](/projects/tgnotify) SDK, so the bot isn't tied to Telegram's API shapes.
- There is no shared server. You deploy your own copy to your Cloudflare account, and tokens are stored AES-GCM encrypted in your own D1 database.
