---
title: "Keyfall"
description: "A browser piano you play with your computer keyboard, mouse, touch or a MIDI keyboard, with a falling-notes song player that finds songs across several sources."
date: "2026-11-28"
techStack: ["TypeScript", "Vite", "Web Audio", "Web MIDI", "GitHub Pages"]
sourceLink: "https://github.com/Shanki200801/keyfall"
demoLink: "https://shanki200801.github.io/keyfall/"
image: "/images/keyfall.png"
---

## The problem

Piano learning tools either need an account and a subscription or only play a fixed song list. I wanted something I could open in a tab, play on my laptop keyboard straight away, and point at almost any song.

## What it does

- **Play anywhere:** computer keyboard, mouse, touch, or a connected MIDI keyboard.
- **Song search** across BitMidi, The Session and Internet Archive, plus drag-and-drop import of MIDI, MusicXML and ABC files or a pasted letter sheet.
- **About 120 instruments** grouped by family, with sustain, transpose and note names in English, German, Solfège and Sargam.
- **Practice tools:** loop a section, step chord by chord, metronome with count-in, tap tempo and a recorder.
- **Export** the loaded song as a MIDI file or render it to a WAV.

### Implementation details

- Fully static, so it hosts for free on GitHub Pages. Songs are fetched from each source in parallel and tagged with where they came from.
- The audio export renders the song offline with the chosen instrument, tempo and transpose rather than recording playback.
- Keyboard layout, labels and keyboard height are adjustable, and a Presentation mode hides all controls.
