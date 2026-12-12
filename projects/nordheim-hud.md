---
title: "Nordheim HUD"
description: "Desktop and home-screen widgets in a cold northern style: a big clock, a made-up calendar, and Hoard, Ember and Saga bars that drain as disk, CPU and RAM fill up. One repo, five platforms."
date: "2026-11-24"
techStack: ["Lua", "QML", "Kotlin", "Rainmeter", "conky"]
image: "/images/nordheim-hud.png"
---

This is a private repository, so there is no source link. The write-up below is the whole story.

## The problem

My [Skyrim HUD for conky](/projects/conky-skyrim-hud) worked on one Linux desktop. I wanted the same look on every screen I use, without a trademark-heavy theme that couldn't ever be shared.

## What it does

- **Five platforms from one repo:** Linux (conky), KDE Plasma 6, Windows (Rainmeter), macOS (Übersicht) and Android home-screen widgets.
- **Original theme:** the Nordheim calendar has seven days (Solvang to Laugvik), twelve months (Wolfmoon to Longnight) and years counted in winters, shown next to the real date.
- **Bars:** Hoard is free disk, Ember is idle CPU and Saga is free RAM. They drain under load.
- **Several widgets** besides the full Trio: clock, date, day, calendar, stack and single bars.

### Implementation details

- Everything is drawn in code, with fonts bundled, so nothing extra needs installing.
- Each platform has its own native implementation (conky and Lua, QML, Rainmeter, Übersicht, and an Android Gradle app), with spec and tests in the repo.
- The Android build has Play Store listing assets prepared.
