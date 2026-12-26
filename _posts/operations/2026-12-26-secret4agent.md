---
title: "secret4agent: Give an AI Agent a Secret Without Pasting It Into the Chat"
date: 2026-12-26
lang: en
ref: secret4agent
categories: [operations]
tags: [mcp, secrets, security, ai-agents, self-hosted, open-source]
read_time: true
---

Every agent setup hits the same wall sooner or later: the agent needs an API key or a password. Paste it into the chat and it sits in the transcript and the model context. Write it to a file and tell the agent the path, and it can read the file and repeat it. [secret4agent](https://github.com/weisser-dev/secret4agent) takes the value out of the conversation.

## How it works

1. The agent calls `request_secret` with a name, a purpose and a destination, for example an `.env` file.
2. I get a link and see who wants what and why. I paste the value into a masked field, or decline.
3. The browser encrypts the value for a key that the requesting daemon generated. The relay only stores ciphertext.
4. The daemon redeems it exactly once, writes it to the destination with mode `0600` and reports a receipt.
5. The ciphertext is deleted. Unused requests expire after 15 minutes by default.

The agent learns the name of the secret and that it arrived, never the value.

## The other direction

Sometimes the agent creates a credential that I need, such as the admin password of a service it just set up. `deliver_secret` generates or reads it on the daemon side and returns a one-time view link. The key is part of the link fragment, which browsers do not send to the server.

## Where the limits are

It is worth being precise about what this does and does not protect. The daemon, a normal program and not the model, knows the value for a moment. The one-time view link works for whoever opens it first, including an agent that ignores the instruction not to. And an agent with full access to the machine can still read the destination file afterwards. secret4agent keeps secrets out of chats, transcripts and logs; it is not a sandbox and not a password manager.

## Running it

The relay is one small container without npm dependencies, meant for your LAN or VPN behind TLS and a login. It speaks MCP, so Claude Code, Codex and other clients can use it, and there is a command line too.

```sh
docker compose up -d
claude mcp add secret4agent --scope user \
  -e S4A_RELAY=https://secret.example.lan \
  -e S4A_ALLOWED_DIRS=/srv/app \
  -- node /opt/secret4agent/bin/secret4agent.js mcp
```

It is an early version (0.3.0), MIT licensed. The [repository](https://github.com/weisser-dev/secret4agent) includes the threat model and the full setup.
