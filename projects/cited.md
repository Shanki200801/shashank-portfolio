---
title: "Cited"
description: "Chat with your documents, with checkable citations. Every claim links to the exact passage it came from, and when the documents don't have the answer, Cited says so instead of guessing."
date: "2026-12-10"
techStack: ["TypeScript", "Python", "PostgreSQL", "pgvector", "Ollama", "Docker"]
sourceLink: "https://github.com/Shanki200801/cited"
image: "/images/cited.jpg"
---

## The problem

Most "chat with your documents" demos answer confidently and cite loosely. You can't tell whether a number came from the contract or from the model's imagination. I wanted answers where every claim can be checked in one click, and a system that abstains when the evidence isn't there.

## What it does

- **Bring documents in** as files, a whole folder or a Google Drive folder.
- **Cited answers:** each claim links to the passage it came from, with the supporting text (or table cells) highlighted.
- **Abstention:** when the documents don't contain the answer, it refuses instead of guessing.
- **Versioning:** uploading a new version of a file replaces the old one, and deleting a document really removes it.
- **Bring your own model:** cloud, local Ollama, in-browser, or your own API key.
- **One command to run:** `docker compose up --build`, no account or API key needed.

### Implementation details

- The whole RAG pipeline is written from scratch: parsing, chunking, embeddings, hybrid search, abstention and citation checking. No LangChain, no LlamaIndex, no chat-with-docs template.
- Postgres with pgvector stores chunks. Retrieval mixes vector and keyword search, and a separate check verifies that each cited passage supports the claim next to it.
- The default model is a small local Qwen running in Ollama, so the project works on a laptop with no keys. A Groq key makes it faster.
- Built as a take-home assignment. An admin screen shows the models, thresholds and evaluation results.
