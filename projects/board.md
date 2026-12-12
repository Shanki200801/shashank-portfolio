---
title: "board"
description: "An AI-sorted personal kanban that runs on your own Cloudflare account for free. Send it a note and Workers AI files it onto the right board, learning from every card you move."
date: "2026-12-06"
techStack: ["TypeScript", "Cloudflare Workers", "D1", "Workers AI", "Google Sign-In"]
sourceLink: "https://github.com/Shanki200801/board"
demoLink: "https://board.shashank200801.workers.dev"
---

## The problem

Notes, ideas and chores end up in five different apps and never get sorted. I wanted a capture box where I send a line of text from anywhere and it lands in the right place without me deciding.

## What it does

- **AI sorting that learns:** new notes are filed by Workers AI using each board's description. Moving a card to another board is remembered and shown to the model as an example next time.
- **Four starting boards** (Personal Projects, Work Projects, IRL Todos, Ideas), each with Todo, Doing and Done.
- **Drag and drop** on touch and desktop, with a "Move to…" menu as a fallback, plus search, and light and dark themes.
- **A JSON API** with bearer auth, so [daybot](/projects/daybot) and any other client can post cards and read a digest.

The live link is my own instance. Sign-in is limited to its owner, so you will land on the login page. You can deploy your own copy to Cloudflare from the repo.

### Implementation details

- No framework and no client build step: server-rendered HTML plus one small JS file.
- Card and board ids are short enough that a Telegram button's callback data fits in 64 bytes.
- Deploys with one button: it forks the repo, creates the D1 database and ships the Worker.
