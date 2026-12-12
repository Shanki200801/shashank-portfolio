---
title: "Almanac Short Videos"
description: "A human-in-the-loop pipeline that turns Almanac's daily learning subject into a 30-40 second vertical video for Reels and Shorts. It stops before publishing so an editor stays in charge."
date: "2026-08-23"
techStack: ["TypeScript", "Node.js", "Gemini", "Kokoro TTS"]
---

This is a private repository, so there is no source link. The write-up below is the whole story.

## The problem

[Almanac](/projects/almanac) gives everyone the same subject each day. A short video of that subject would bring people in, but fully automated posting produces confident mistakes at scale.

## What it does

- **Creates a draft every day** from the Almanac subject, runnable from cron: a factual brief, a script, generated assets, captions and a rendered MP4.
- **Stops before publishing.** An editor reviews every stage and uploads natively to Instagram and YouTube.
- **Written content rules:** a content guide and quality checklist decide what passes review.

### Implementation details

- Voice-over uses local Kokoro text-to-speech, and Gemini drafts the brief and script.
- Built around documents first (product, architecture, integration with Almanac, free-tool evaluation, roadmap) so each stage can be swapped without redoing the pipeline.
- Free and open tools are preferred throughout, with the tool trade-offs recorded in the repo.
