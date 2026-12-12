---
title: "NPC Hearth"
description: "Make your own NPCs for Skyrim Special Edition without the Creation Kit: pick a face, a home, a daily routine and dialogue, then install them as a mod."
date: "2026-12-04"
techStack: ["C#", ".NET 10", "Avalonia", "Skyrim SE/AE", "Mod Organizer 2"]
sourceLink: "https://github.com/Shanki200801/npc-hearth"
image: "/images/npc-hearth.png"
---

## The problem

Adding a single custom character to Skyrim normally means learning the Creation Kit, which is slow and easy to break. I wanted modders and players to describe an NPC in plain terms and get a working plugin out.

## What it does

- **Pick a face** from every NPC in your load order, with portraits drawn from your own game files.
- **Choose a home** from about 1,300 real places, including ones added by your mods.
- **Set habits** by starting from a routine like Tradesperson or Night owl and changing any hour.
- **Write dialogue:** greetings, farewells and branching topics, with your own recordings or subtitles.
- **Follower switch, factions, spells, gear and level** as optional properties.
- **Install** straight into Mod Organizer 2, or export a zip for Vortex.

| Habits | Dialogue |
|---|---|
| ![Planning a day](/images/npc-hearth-habits.png) | ![Writing a conversation](/images/npc-hearth-dialogue.png) |

### Implementation details

- Ships no game files. It reads your own installation, and on Linux it finds Mod Organizer 2 inside Wine and Proton prefixes.
- The output is light plugins, so NPCs don't use up load order slots, and they need no SKSE plugins.
- Status is early: the plugins pass automated checks against real game data, but they haven't been played in game yet.
