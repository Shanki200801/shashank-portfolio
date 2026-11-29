---
title: "QShare"
description: "A cross-platform, end-to-end encrypted file transfer CLI in Go. Short one-time codes, PAKE-derived keys, WebRTC peer-to-peer with NAT traversal, and an automatic fallback to a WebSocket relay."
date: "2025-06-08"
techStack: ["Go", "WebRTC (pion)", "PAKE", "AES-256-GCM", "WebSockets", "Docker", "Render", "GoReleaser", "GitHub Actions"]
sourceLink: "https://github.com/Shanki200801/qshare-cli"
---

## Why I built it

I wanted to learn Go properly. Not by following a tutorial, but by picking a problem that would force me into the parts of the language people actually struggle with: goroutines, channels, `io.Reader`/`io.Writer` plumbing, byte-level protocol design, and error handling without exceptions.

The problem I picked was one I hit constantly: sending a file from one machine to another. The usual options are all slightly wrong. Email caps the size. Cloud drives mean uploading a private file to someone else's computer and then hunting for the share settings. Chat apps re-compress your images. [magic-wormhole](https://github.com/magic-wormhole/magic-wormhole) gets this right, so I set out to rebuild that idea in Go and understand every layer of it.

The result is **QShare**: one command on each machine.

```bash
# On the sending machine
qshare holiday.jpg
# Your code is: 417-amber-falcon-river

# On the receiving machine
qshare 417-amber-falcon-river
```

It works between Windows, macOS and Linux, on any network, with a one-line installer for each.

## How it works

1. **A one-time code.** `417` is a public room number. `amber-falcon-river` is a password: three words from a 256-word list, generated with `crypto/rand`.
2. **Rendezvous over WebSocket.** Both peers connect to a small Go relay, which pairs them by room and then just forwards bytes. WebSocket (rather than raw TCP) lets it run on free HTTP-only hosting and pass through firewalls on port 443.
3. **PAKE turns the short code into a strong key.** A password-authenticated key exchange (SPAKE2-style, on P-256) gives both sides the same session key. Neither the relay nor an eavesdropper can brute-force the code offline. An attacker gets one online guess, and a wrong guess burns the code.
4. **Direct connection first.** The peers exchange WebRTC offers through the relay, encrypted so the relay can't tamper with them. ICE and STUN then try to punch through NAT for a direct, DTLS-encrypted data channel.
5. **Relay as fallback.** If no direct path opens within 10 seconds (VPNs, symmetric NAT, corporate firewalls), the data keeps flowing through the relay, still end-to-end encrypted.
6. **Chunked, authenticated streaming.** 64 KiB AES-256-GCM chunks with counter nonces and an authenticated "final" flag (the STREAM construction). Tampering, reordering *and* truncation are all detected, and a SHA-256 of the whole file is checked before the receiver keeps it.

## What I learned

- **The first version didn't work, and deploying it is how I found out.** A `fmt.Sscanf` pattern relied on C-style scansets that Go doesn't support. A throwaway `bufio.Reader` silently swallowed the bytes after the handshake. A `select {}` leaked a goroutine per connection. The lesson: an end-to-end test on day one would have caught all three.
- **Hashing a short code is not key derivation.** `SHA-256(code)` over ~115k possible codes can be brute-forced in milliseconds by anyone holding the ciphertext. PAKE exists exactly for this problem.
- **Chunked encryption needs more than per-chunk AEAD.** Without counter nonces and a final-chunk flag, an attacker can drop, reorder or cut off chunks undetected.
- **NAT traversal is an empirical problem.** `qshare doctor` asks several STUN servers from one UDP socket and compares the ports they report, which tells cone NAT apart from symmetric NAT. Over IPv4, my home connection turned out to be symmetric NAT, so hole punching fails there. A real transfer between two ISPs (home broadband ↔ phone hotspot) still went direct over IPv6: the relay carried 7 KB for a 50 MB file.
- **Keep everything behind `io.Reader`/`io.Writer`.** The same protocol code runs over a WebSocket, a WebRTC data channel, or an in-memory pipe in tests.

## Shipping it

The relay runs as a Docker container on Render's free tier (Singapore). The CLI is released with GoReleaser for Linux, macOS and Windows, with one-line installers (shell and PowerShell) that verify checksums. CI runs the full test suite, including direct P2P transfers, on all three operating systems, plus an end-to-end matrix with the real binaries (0 B to 200 MiB, folders, wrong codes, forced fallback). After each release, the installers are tested on clean machines. Review and cross-OS CI caught a spoofable rate limit and a Windows-only filename bug before users did.

I first built QShare in mid-2025. In late 2026 I rebuilt it into its current form, working with an AI pair-programmer. I set the goals (actually deployed, free to host, truly peer-to-peer), made the calls, and made sure I can explain every layer.

## Known limitations

- No TURN server: when both peers are behind hostile NATs, the relay carries the data, which is slower and capped at 2 GiB on the free tier.
- No resume for interrupted transfers yet.
- The free relay sleeps overnight, so the first transfer then waits about a minute for a cold start.
