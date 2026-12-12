---
title: "Khatify"
description: "A local-first UPI expense tracker for Android. Share a payment receipt screenshot, and it reads the amount, payee and date on the phone, then files the entry. No account and nothing is uploaded."
date: "2026-12-03"
techStack: ["React Native", "Expo", "TypeScript", "SQLCipher", "Drizzle", "ML Kit OCR"]
image: "/images/khatify.png"
---

This is a private repository, so there is no source link. The write-up below is the whole story.

## The problem

Most of my spending is UPI payments across several apps, and none of them gives one clean record. Expense trackers want bank access or an account. I wanted to log a payment in a couple of taps from the receipt screenshot itself, with the data staying on my phone.

## What it does

- **Share a receipt to the app:** open any UPI receipt, tap Share and pick Khatify. A confirm card shows the amount, payee and date it read.
- **Learns payees:** it remembers labels per payee, applies them next time, and records every correction so parsing improves.
- **Home, Payments, To review and Settings** screens: a monthly total, searchable and filterable payments, and an inbox for entries with a doubtful field.
- **Duplicate detection** by UPI reference number or image hash, and failed or pending payments are shown but not counted.
- **Capture options:** batch photo import, and a Quick Settings tile that reads one frame of the current screen and never saves it.
- **Extras:** budgets, bulk edit, CSV export, app lock, encrypted backup and restore, and English and Hindi.

### Implementation details

- OCR runs on the phone with ML Kit, with a Devanagari pass when no amount is found. Receipt parsing is built and tested against real screenshots from several UPI apps.
- Parsing rules ship as a signed "parser pack" with rollback, so a broken update can be undone.
- The database is encrypted with SQLCipher. The key lives in the Android Keystore, and Android backup is off so the key and data can't be restored on another device.
- Money is stored as integer paise everywhere, with tests against float drift.
- Checked on an emulator and a real Motorola phone, with an automated script that fails the build if a forbidden permission appears in the manifest.
