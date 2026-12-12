---
title: "docufunnel"
description: "Mail with attachments in, structured rows out. A config-driven document ETL with two editions: a zero-install Google Sheet and a Python package on PyPI."
date: "2026-09-03"
techStack: ["Python", "Gemini", "Docling", "Google Apps Script", "GitHub Actions"]
sourceLink: "https://github.com/Shanki200801/docufunnel"
---

## The problem

Invoices, forms and reports keep arriving as email attachments, and every team writes a new one-off script to copy the numbers into a sheet. I wanted one pipeline where the only thing that changes per use case is a config file.

## What it does

- **Five stages:** source, store, normalize, extract, sink. Each is an adapter chosen by a `type:` string in YAML.
- **Swap pieces with config:** Gmail for a watched folder, Sheets for CSV or JSONL, regex for Gemini extraction.
- **Two editions:** a copy-a-Sheet Apps Script version for non-technical users, and a Python package for developers and higher volume.
- **Many formats:** PDF, images, DOCX, XLSX, PPTX, HTML, CSV and EPub, with OCR fallback for scanned pages.
- **Runs free** on GitHub Actions cron, and is published on PyPI.

### Implementation details

- The Apps Script edition needs one secret (the Gemini key) because it already runs as the signed-in user, so there is no OAuth client or app password to set up.
- The Python edition supports many rows per document with `records_path`, and has no runtime cap, unlike Apps Script's six minutes.
- Both editions use the same five stages, so moving up from the Sheet to Python costs no relearning.
