---
title: "musescore-to-musicxml"
description: "Turns a MuseScore score page into a validated MusicXML file: fetch the vector SVG through a real browser, run Audiveris OMR, then check and repair the result against ground truth decoded from the SVG."
date: "2026-12-10"
techStack: ["Python", "Audiveris", "Chrome DevTools Protocol", "SVG", "MusicXML"]
---

This is a private repository, so there is no source link. The write-up below is the whole story.

## The problem

I wanted a piano piece as MusicXML, but MuseScore's download sits behind a sign-in wall and Cloudflare blocks curl and headless browsers. Optical music recognition (OMR) on a screenshot is good, but never exact.

## What it does

- **Fetches the score's vector SVG** through a headed Chrome using my own profile, since the public page loads fine there.
- **Rasterizes it and runs Audiveris** to get a first MusicXML.
- **Validates against the SVG itself:** every notehead's exact pitch and every 8va line is recovered from the geometry and diffed against the OMR output.
- **Repairs mechanically:** wrong-octave notes, spurious or missing 8va marks, tempo and credits are fixed from that ground truth, not guessed.

### Implementation details

- Battle-tested on one real score: 1 page, 39 measures, 306 pitched notes. The case study is written up in the repo.
- Related: [piano-beginner-songs](https://github.com/Shanki200801/piano-beginner-songs) holds beginner pieces converted from MuseScore.
