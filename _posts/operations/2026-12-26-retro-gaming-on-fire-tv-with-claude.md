---
title: "Retro Gaming on an Old Fire TV, Built With Claude: PS1 and Atari First"
date: 2026-12-26
lang: en
ref: retro-gaming-on-fire-tv-with-claude
categories: [operations]
tags: [fire-tv, homelab, retro-gaming, emulation, claude, ai-agents]
read_time: true
---

I have an old Fire TV stick that stopped earning its shelf space once I switched to Jellyfin for actual TV and movies. Rather than let it sit in a drawer, I wanted it to do one thing well: load up classic PlayStation and Atari games without me plugging in a laptop or finding a spare console. Everything below is the private, LAN-only setup I built for that with Claude - no public repo, no screenshots, just the approach, since the interesting part is the decisions, not the UI.

## Start from the file layout, not the catalog

Before writing any code, Claude and I agreed on one rule: the list of available games should never be something a person types into a config file by hand. Instead, each system gets exactly two folders on the NAS - `roms` and `bios` - named after the system itself (`atari2600`, `atari5200`, `atari7800`, `ps1`, and so on). A small self-hosted web page just reads those folders directly. Drop a ROM in, it shows up; delete it, it's gone. No database to get out of sync with the disk, and no step where I (or an agent) could forget to register a new game.

That sounds obvious in hindsight, but it is the decision that made everything else tractable: once "what exists" is just "what's on disk", an agent can reason about missing BIOS files, broken filenames, or duplicate titles by looking at the same folders a human would.

## Atari runs entirely in the browser - PS1 does not

The Atari 2600, 5200 and 7800 all run through WebAssembly emulator cores loaded straight into the page. The 2600 needs no BIOS file at all; the 5200 and 7800 each have an optional BIOS file that improves accuracy and boot behavior when present, with a built-in fallback when it's missing. Once the page has loaded a core, everything happens in the browser - no server round-trip per frame, which matters a lot on hardware as weak as a Fire TV.

PS1 is a different story. The same in-browser approach technically works, but a Fire TV's built-in browser (its WebView) has a tight memory ceiling and no real threading, and the result was noticeably choppy in testing - not broken, just not good enough to actually enjoy. This is where having Claude as a build partner paid off in a very concrete way: instead of accepting "slow but technically running", we looked at what else was already available on the homelab and decided to stream PS1 from there instead, the same way a couple of newer consoles already get streamed to other devices in the house. The Fire TV just displays a video feed and sends back controller input; the actual emulation happens on a machine that has the headroom for it. Everything PS1-related - BIOS handling included - follows the same disk-first convention as the Atari systems, so switching a game between "runs locally" and "streamed" was a config decision, not a rewrite.

## Making the Fire TV feel native

A Fire TV's home screen doesn't let you pin an arbitrary website as if it were an app, so the last piece is a thin wrapper app: it opens the same page full-screen and maps the remote's D-pad and buttons to game input, so turning on the TV and picking a game feels like using any other app tile - no browser chrome, no typing a URL with a remote.

## What Claude actually changed here

The genuinely useful part of working with an agent on this wasn't writing the emulator glue code - that's well-trodden ground. It was having something to think out loud with about hardware constraints I'd only discover by testing: how choppy is "too choppy" on a 2 GB WebView, does a BIOS file change anything if a core already has a fallback, which systems are worth running locally versus letting the existing homelab game server handle. Because the whole setup is disk-first and config-driven rather than hardcoded, those calls stayed cheap to revisit once we actually saw PS1 struggle instead of guessing in advance that it would.
