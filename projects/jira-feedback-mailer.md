---
title: "Jira Feedback Mailer"
description: "A Google Apps Script that emails a pre-filled Google Form link when a Jira Cloud ticket moves into a status you choose. No Jira admin access, no webhooks, no server."
date: "2026-11-25"
techStack: ["Google Apps Script", "JavaScript", "Jira Cloud API", "Gmail", "clasp"]
sourceLink: "https://github.com/Shanki200801/jira-feedback-mailer"
---

## The problem

I wanted reporters to be asked for feedback when their ticket reached Done, but I had no Jira admin rights. That rules out webhooks, Automation rules and Marketplace apps.

## What it does

- **Polls Jira** every few minutes with an ordinary account and API token, looking for tickets that recently changed to a chosen status.
- **Emails a pre-filled Google Form link** (with the ticket key filled in) from your own Google account.
- **Sends each ticket at most once:** a `Sent` sheet logs every ticket and is the source of truth for deduplication.
- **Configured from a sheet:** statuses, recipients (reporter, assignee or a custom field), form link, sender and templates all live in a `Config` tab.

### Implementation details

- Runs on Google's infrastructure for free, with no server to host.
- Installs by pasting one file into a sheet's Apps Script editor, or with clasp for developers who want the deployment synced to the repo.
