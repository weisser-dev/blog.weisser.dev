---
title: "VisionClaude v2: Giving My Claude Code Session Eyes, Ears and My Language"
date: 2026-12-26
lang: en
ref: visionclaude-v2
categories: [projects]
tags: [wearables, claude-code, agents, open-source, homelab, tailscale]
read_time: true
---

In my post on [wearable interfaces for coding agents](/blog/2026/11/14/wearables-and-coding-agents/) I wrote about following an agent from a pair of glasses. That was about the agent talking to me. This project is about the other direction: the agent seeing what I see.

[VisionClaude](https://github.com/mrdulasolutions/visionclaude) by [@mrdulasolutions](https://github.com/mrdulasolutions) already does that. An iPhone app streams a camera frame and my spoken question to a small channel server, the server hands both to a running Claude Code session, and the answer comes back as speech. Because it is my own Claude Code session, the answer can use every MCP tool and skill I already have.

The project has 447 stars and 114 forks, but no commits since May 2026, and its open pull requests had no answer. So I picked it up as **[VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2)**.

![The VisionClaude v2 project page with a concept preview of the glasses view: a menu seen through the lenses and a short answer card in the right lens.]({{ '/assets/img/projects/visionclaude-v2/visionclaude-v2-page-en.jpg' | relative_url }})

*Screenshot of the [project page](https://weisser-dev.github.io/visionclaude-v2/). The card in the lens is a concept for Meta Ray-Ban Display; today the answer is spoken.*

## How it works

The app does not talk to a cloud service of its own. It connects over WebSocket to the channel server, which runs next to Claude Code as an MCP server with the experimental `claude/channel` capability. Each message arrives in the session as an event with the text, the image path and a few attributes. Claude answers through a `reply` tool, and the server turns that into ElevenLabs audio or lets the phone speak it.

That design keeps the important parts where they were: the model connection, the login, the tools and the permissions all stay with Claude Code. The phone is only a camera, a microphone and a speaker.

## Picking up an orphaned project

I started with the six open pull requests in the original repository:

- **Merged:** security fixes in the channel server ([#6](https://github.com/mrdulasolutions/visionclaude/pull/6)), removing committed local configuration ([#8](https://github.com/mrdulasolutions/visionclaude/pull/8)), the move to Meta Wearables SDK 1.2.0 with Oakley Meta HSTN support ([#12](https://github.com/mrdulasolutions/visionclaude/pull/12)) and an Android app ([#7](https://github.com/mrdulasolutions/visionclaude/pull/7)).
- **Superseded:** an earlier SDK 1.1.1 port ([#10](https://github.com/mrdulasolutions/visionclaude/pull/10)), because #12 takes the same approach on a newer SDK.
- **Not merged:** a web client ([#11](https://github.com/mrdulasolutions/visionclaude/pull/11)) that forwarded every message and image to another local service by default and added an endpoint without a token check.

I left a comment on each one so the authors know where their work went.

Then I went through the forks. Of 114, 52 had commits of their own, but most of them were a GitHub Actions workflow for an unsigned IPA or a pinned SDK version: everyone ran into the same build problem. A few had real improvements, and I took those over with their authors in the commit history: a fix for WebSocket connections that doubled on every reconnect, HTTP over Tailscale MagicDNS, saying "stop" to interrupt, a Read & Translate mode, and the idea of tapping the glasses to talk.

## What v2 adds

**Your language.** The original app was English only. v2 follows the phone's language: speech recognition, the Apple voice and Claude's reply. Every message carries a `lang` attribute, and the channel tells Claude to answer in that language even if the mode prompt or the text in the picture is in another. The app UI is translated to German.

**Model selection in the app.** Sonnet, Opus or Haiku, with one tap in the settings. The server switches the running session by typing `/model` into its terminal and saves the choice for the next start. For voice I default to Sonnet; waiting for an answer while looking at something feels long very quickly.

**A home server instead of a laptop.** The original setup assumes a Mac on the desk. I run the channel in a Docker container on my home server: Claude Code with my subscription login in tmux, a restart loop, and a health check. Port 443 makes the app use `https` and `wss`, so it works behind Caddy or `tailscale serve`, and the phone reaches it from anywhere in the tailnet.

## The prompt I did not automate

Channels are a research preview. Starting Claude Code with a channel that is not on the approved list needs the flag `--dangerously-load-development-channels`, and Claude Code asks for confirmation on every start.

On a server that means: after every container restart, someone has to press Enter. I could have scripted that with `tmux send-keys`, and I decided not to. The prompt is a safety check for the person running the session, and a script that always answers yes removes it. Instead the container's health check says so: `docker ps` shows the container as unhealthy, with the reason "waiting for the development channel confirmation". It is a small annoyance, and an honest one.

## What is not done yet

- The glasses work with the new SDK in Developer Mode, but I have not tested every model. The Android app came in as a pull request; I have not run it myself.
- Meta Ray-Ban Display support is a plan, not a feature. One fork already draws answer cards with Meta's display API, which is the best starting point. Gestures with the Meta Neural Band come after that; tapping the glasses already interrupts or toggles listening.
- Installing still means building the iOS app with Xcode. On a separate branch I am sketching an npm installer for the server and thinking about TestFlight and the App Store. A paid app would not remove the need for your own computer with Claude Code, and "Claude" in an app name is a trademark question to settle first.

## How it relates to OpenGlassUI

[OpenGlassUI](https://github.com/weisser-dev/openglassui) is my interface for following agents on glasses: what is waiting, what needs a decision. VisionClaude v2 is the input side: camera and voice into a Claude Code session. I would like the two to meet on the display, but today they are separate projects with separate limits.

If you have a Claude Code setup and a phone, [try VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2). Issues and pull requests are welcome, and the [project page](https://weisser-dev.github.io/visionclaude-v2/) shows the glasses preview. It is an independent open-source project and not affiliated with Anthropic or Meta.

## Sources

- VisionClaude, [original repository](https://github.com/mrdulasolutions/visionclaude), accessed 26 December 2026.
- VisionClaude v2, [repository](https://github.com/weisser-dev/visionclaude-v2) and [project page](https://weisser-dev.github.io/visionclaude-v2/), accessed 26 December 2026.
- Meta, [Wearables Device Access Toolkit for iOS](https://github.com/meta/meta-wearables-dat-ios), repository, accessed 26 December 2026.
