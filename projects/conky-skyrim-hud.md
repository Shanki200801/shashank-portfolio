---
title: "conky-skyrim-hud"
description: "A Skyrim-style desktop HUD for conky: a big Cinzel clock, the Tamrielic date, and Magicka, Health and Stamina bars that drain as your disk, CPU and RAM fill up."
date: "2026-11-24"
techStack: ["Lua", "Cairo", "conky", "Linux"]
sourceLink: "https://github.com/Shanki200801/conky-skyrim-hud"
image: "/images/conky-skyrim-hud.png"
---

## The problem

System monitors are dense and ugly. I wanted a desktop widget that tells me the same things (disk, CPU and RAM) in a form I would actually enjoy looking at.

## What it does

- **Time** in Cinzel with a soft shadow and an ornamental divider.
- **Tamriel date,** like *Tirdas, 24th of Sun's Dusk, 4th Era 201*, next to the real date.
- **Bars:** Magicka is free disk, Health is idle CPU, Stamina is free RAM. Full bars mean a healthy system, and they drain under load like in the game.

### Implementation details

- Drawn entirely with Lua and Cairo, with no images, updating every two seconds.
- Position is overridable through a git-ignored `local.lua`, which works around window managers that ignore `xinerama_head` on multi-monitor setups.
- Fan-made and not affiliated with Bethesda. It grew into the multi-platform [Nordheim HUD](/projects/nordheim-hud).
