---
title: "OpenGlassUI and VisionClaude v2: Coding Agents on Smart Glasses, in Both Directions"
date: 2026-12-26
lang: en
ref: visionclaude-v2
categories: [projects]
tags: [wearables, claude-code, agents, open-source, homelab, tailscale]
read_time: true
---

In my post on [wearable interfaces for coding agents](/blog/2026/11/14/wearables-and-coding-agents/) I introduced [OpenGlassUI](https://github.com/weisser-dev/openglassui): an interface for following an agent from a pair of glasses. That is one direction, the agent talking to me. This post is about the other direction, the agent seeing what I see, and about what the two projects taught each other.

## The other direction: VisionClaude

[VisionClaude](https://github.com/mrdulasolutions/visionclaude) by [@mrdulasolutions](https://github.com/mrdulasolutions) turns a phone or Meta glasses into the eyes and ears of a Claude Code session. The app sends a camera frame and my spoken question to a small channel server, the server hands both to a running Claude Code session, and the answer comes back as speech. Because it is my own session, the answer can use every MCP tool and skill I already have.

The project has 447 stars and 114 forks, but no commits since May 2026, and its open pull requests had no answer. So I picked it up as **[VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2)**.

![The VisionClaude v2 project page with a concept preview of the glasses view: a menu seen through the lenses and a short answer card in the right lens.]({{ '/assets/img/projects/visionclaude-v2/visionclaude-v2-page-en.jpg' | relative_url }})

*Screenshot of the [project page](https://weisser-dev.github.io/visionclaude-v2/).*

### How it works

The app does not talk to a cloud service of its own. It connects over WebSocket to the channel server, which runs next to Claude Code as an MCP server with the experimental `claude/channel` capability. Each message arrives in the session as an event with the text, the image path and a few attributes. Claude answers through a `reply` tool, and the server turns that into ElevenLabs audio or lets the phone speak it.

The model connection, the login, the tools and the permissions all stay with Claude Code. The phone is only a camera, a microphone, a speaker and now a display controller.

### Picking up an orphaned project

I started with the six open pull requests in the original repository:

- **Merged:** security fixes in the channel server ([#6](https://github.com/mrdulasolutions/visionclaude/pull/6)), removing committed local configuration ([#8](https://github.com/mrdulasolutions/visionclaude/pull/8)), Meta Wearables SDK 1.2.0 with Oakley Meta HSTN support ([#12](https://github.com/mrdulasolutions/visionclaude/pull/12)) and an Android app ([#7](https://github.com/mrdulasolutions/visionclaude/pull/7)).
- **Superseded:** an earlier SDK 1.1.1 port ([#10](https://github.com/mrdulasolutions/visionclaude/pull/10)), because #12 takes the same approach on a newer SDK.
- **Not merged:** a web client ([#11](https://github.com/mrdulasolutions/visionclaude/pull/11)) that forwarded every message and image to another local service by default and added an endpoint without a token check.

I left a comment on each one so the authors know where their work went. Then I went through the forks. Of 114, 52 had commits of their own, but most were a GitHub Actions workflow for an unsigned IPA or a pinned SDK version: everyone ran into the same build problem. A few had real improvements, and I took those over with their authors in the commit history: a fix for WebSocket connections that doubled on every reconnect, HTTP over Tailscale MagicDNS, saying "stop" to interrupt, a Read & Translate mode and the idea of tapping the glasses to talk.

### What v2 adds

- **Your language.** The app follows the phone's language: speech recognition, the Apple voice and Claude's reply. Every message carries a `lang` attribute, and the channel tells Claude to answer in it even if the mode prompt or the text in the picture is in another language. The app UI is translated to German.
- **Model selection in the app.** Sonnet, Opus or Haiku with one tap. The server switches the running session by typing `/model` into its terminal and keeps the choice for the next start. For voice I default to Sonnet; waiting for an answer while looking at something feels long very quickly.
- **A home server instead of a laptop.** I run the channel in a Docker container on my home server: Claude Code with my subscription login in tmux, a restart loop and a health check. Port 443 makes the app use `https` and `wss`, so it works behind Caddy or `tailscale serve`, and the phone reaches it from anywhere in the tailnet.

## Web app or native app

The obvious next step was the display. OpenGlassUI already shows agents on the Meta Ray-Ban Display and is controlled with the Neural Band, so my first plan was to reuse its approach. OpenGlassUI is a **web app on the glasses**: Meta AI installs it from a URL, the band's gestures arrive as keyboard events (swipes as arrow keys, a pinch as Enter, back as Escape), and the page needs a public HTTPS address through a tunnel.

VisionClaude is a native iOS app that already uses Meta's Wearables Device Access Toolkit for the glasses camera. Looking at version 1.2 of that SDK, it turned out to have experimental modules for exactly what I needed: **MWDATDisplay** renders text, buttons, images and icons on the Ray-Ban Display, and **MWDATInputs** reports Neural Band, touchpad and button gestures as events. There are also modules for on-glasses speech recognition and motion, and a mock device for testing.

That changes the architecture. The glasses talk to the phone over Bluetooth; Tailscale is only needed between the phone and the server. No glasses web app, no public tunnel.

![The simulated Meta Ray-Ban Display showing a VisionClaude answer card: page 1 of 3 with a description of a German menu, and the buttons Next and Done.]({{ '/assets/img/projects/visionclaude-v2/display-answer-card-en.jpg' | relative_url }})

*VisionClaude's answer card on the SDK's simulated Meta Ray-Ban Display. Not yet tested on real glasses.*

The display now shows a home card with the current mode and its quick actions, a live transcript while I speak, a thinking card, the answer split into pages and an error card. The gestures:

| Gesture | Action |
|---|---|
| Swipe up / down | Move the focus between buttons |
| Pinch | Run the focused button, for example ask about the current camera frame |
| Swipe left / right | Change the mode, or turn pages on an answer |
| Back | Interrupt Claude or close the card |
| Touchpad tap | Start or stop listening |

### What came over from OpenGlassUI

Not the code, but the lessons about a small display:

- **Short pages that never cut a word.** Answers are split at sentence boundaries, the way OpenGlassUI splits long answers before reading them aloud.
- **The app owns the focus.** In the SDK's simulator the display neither moved the focus nor clicked a button on a pinch. So VisionClaude keeps the focus itself and ignores a second trigger right after the first, in case the real glasses also click the button.
- **Nothing is sent without a gesture.** A question only goes out on a pinch or when I speak; the display never acts on its own.
- **Test without hardware.** OpenGlassUI has a browser simulator; VisionClaude now has a debug-only glasses simulator built on the SDK's mock device, with a display preview, gesture buttons and a test video as the camera.

## The prompt I did not automate

Channels are a research preview. Starting Claude Code with a channel that is not on the approved list needs the flag `--dangerously-load-development-channels`, and Claude Code asks for confirmation on every start. On a server that means: after every container restart, someone has to press Enter.

I could have scripted that with `tmux send-keys`, and I decided not to. The prompt is a safety check for the person running the session, and a script that always answers yes removes it. Instead the container's health check reports it: `docker ps` shows the container as unhealthy, with the reason "waiting for the development channel confirmation". A small annoyance, and an honest one.

## What is not done yet

- **Real hardware.** The display cards and gestures run in the SDK's simulator. On the actual Ray-Ban Display and Neural Band they still need testing.
- **Other glasses and Android.** The glasses camera works with the new SDK in Developer Mode, but I have not tested every model. The Android app came in as a pull request; I have not run it myself.
- **Installation.** The iOS app still has to be built with Xcode. On a separate branch I am sketching an npm installer for the server and thinking about TestFlight and the App Store. A paid app would not remove the need for your own computer with Claude Code, and "Claude" in an app name is a trademark question to settle first.

## Where the two projects meet

OpenGlassUI and VisionClaude v2 come at the same idea from opposite ends. OpenGlassUI is the output side: what is waiting, what needs a decision, across Codex, Claude Code, Kiro and other agents. VisionClaude is the input side: camera and voice into one Claude Code session. With native display and gesture support in VisionClaude, the natural next step is to bring OpenGlassUI's decisions to it: an approval or a question from Claude Code as a card on the display, answered with a pinch.

Today they are separate projects with separate limits. If you have Claude Code and a phone, [try VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2); if you follow agents from your desk, [OpenGlassUI](https://github.com/weisser-dev/openglassui) is the other half. Issues and pull requests are welcome in both. Both are independent open-source projects and not affiliated with Anthropic or Meta.

## Sources

- VisionClaude, [original repository](https://github.com/mrdulasolutions/visionclaude), accessed 26 December 2026.
- VisionClaude v2, [repository](https://github.com/weisser-dev/visionclaude-v2) and [project page](https://weisser-dev.github.io/visionclaude-v2/), accessed 26 December 2026.
- OpenGlassUI, [README and support matrix](https://github.com/weisser-dev/openglassui#readme), accessed 26 December 2026.
- Meta, [Wearables Device Access Toolkit for iOS](https://github.com/meta/meta-wearables-dat-ios), repository and changelog for version 1.2.0, accessed 26 December 2026.
