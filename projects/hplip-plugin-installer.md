---
title: "hplip-plugin-installer"
description: "A small script that installs HP's proprietary HPLIP plugin when hp-plugin crashes with 'Unable to load pkit' on Linux Mint 22 and Ubuntu 24.04."
date: "2026-11-24"
techStack: ["Shell", "Linux", "CUPS", "HPLIP"]
sourceLink: "https://github.com/Shanki200801/hplip-plugin-installer"
---

## The problem

On Linux Mint 22 and Ubuntu 24.04, `hp-plugin` fails before copying any files, even with `sudo`, and printing then breaks. The CUPS log shows the plugin version not matching, or a missing `lj.so`. This hits printers that need the plugin, such as the LaserJet Pro M1132, M1136 and P1102.

## What it does

- **Downloads HP's plugin, verifies it and installs it** without going through the broken `hp-plugin` tool.
- **`--dry-run`** downloads, verifies and unpacks only, needing no root.
- **`--yes`** accepts HP's licence without prompting, for scripted setups.
- After install, power-cycle the printer and print a test page with `lp`.

### Implementation details

- It looks up the matching plugin in HP's own plugin index and verifies the download before installing.
- Files are installed with HPLIP's own copy routine, the same code `hp-plugin` runs, minus the PolicyKit step that breaks.
