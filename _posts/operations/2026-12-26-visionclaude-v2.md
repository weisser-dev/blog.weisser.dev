---
title: "VisionClaude v2: Your Phone or Meta Glasses as Eyes and Ears for Claude Code"
date: 2026-12-26
lang: en
ref: visionclaude-v2
categories: [operations]
tags: [mcp, claude, ai-agents, wearables, open-source]
read_time: true
---

[VisionClaude](https://github.com/mrdulasolutions/visionclaude) by [@mrdulasolutions](https://github.com/mrdulasolutions) connects a phone or a pair of Meta Ray-Ban glasses to a running Claude Code session. You point the camera at something and ask about it, Claude answers by voice, and it can use the MCP tools and skills of that session. The original had no commits since May 2026 and its pull requests went unanswered, so I continued it as [VisionClaude v2](https://github.com/weisser-dev/visionclaude-v2).

```
iPhone / Android / glasses  ->  channel server (MCP)  ->  Claude Code
      camera + voice              WebSocket              your tools and skills
```

## Why the channel approach

The interesting part is that this is not another assistant app with its own prompt and its own small set of tools. The phone talks to an MCP channel server, and that server feeds your existing Claude Code session. Whatever the session can do, you can ask for by voice, with a camera picture attached.

## What v2 adds

- **Language selection** for speech recognition, Apple's voices and Claude's replies.
- **A German app** next to the English one.
- **Model selection** (Sonnet, Opus, Haiku) from the phone, applied to the running session.
- **A Docker image** for running channel mode on a home server, and TLS support behind a reverse proxy.
- **Meta Wearables SDK 1.2.0** and an **Android app** for the phone camera. Glasses are not supported on Android yet.
- **Security fixes** in the channel server.

The protocol stays the same, so existing setups keep working.

## Built from other people's work

Much of v2 is community work that was already there: I merged open pull requests from the original repository and picked up changes from forks, with the original authors kept in the commit messages. The [README](https://github.com/weisser-dev/visionclaude-v2#merged-from-the-original-repository) lists who contributed what, and also which pull request I did not merge and why.

## Before you try it

A camera and a voice channel into an agent that can use tools deserves some care. The channel token controls access to your session, and text inside a camera image can try to give Claude instructions. Keep the permission prompts on, and only use the hands-free mode on a private network you control. Camera images are sent to Claude like any other message, so think about who and what is in the picture.

The [project page](https://weisser-dev.github.io/visionclaude-v2/) has a preview, the [repository](https://github.com/weisser-dev/visionclaude-v2) has the setup. It is MIT licensed and not affiliated with Anthropic or Meta. Next on the roadmap: showing replies on the Meta Ray-Ban Display and gesture control.
