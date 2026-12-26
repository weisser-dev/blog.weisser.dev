---
title: "GoodHabitsMCP: Take a Walk, Earn Tokens for Your AI Agents"
date: 2026-12-26
lang: en
ref: good-habits-mcp
categories: [operations]
tags: [mcp, ai-agents, habits, health, open-source]
read_time: true
---

Working with AI agents is hard to put down. There is always one more prompt, and the walk, the gym and the laundry wait until tomorrow. A habit app is one more thing to forget, but the agent is there every day.

It started as one rule in my agent instructions: before a new task, ask whether I did some housework today, and if not, ask again in 45 minutes. It helped, but every session asked on its own and at random. [GoodHabitsMCP](https://github.com/weisser-dev/good-habits-mcp) turns the rule into a small local server that all agents share.

![GoodHabitsMCP dashboard with earned tokens, two AI subscriptions and the quests of the week](/assets/img/projects/good-habits-dashboard.png){: width="420"}

## How it works

You name your AI subscriptions, your quests (walk, sport, chores) and how often per week you want to do them. Each subscription includes some *quest tokens* per reset window. A small task costs 1, a medium one 2, a large one 4. Once the included tokens are used up, you spend the ones you earned with quests.

## Nudging without getting in the way

The rules matter more than the code:

- Running work is never blocked, charged or interrupted.
- A quest is only offered with a new request from you, after 80% of the tokens are spent.
- At least 45 minutes between questions, at most four per day, none between midnight and six.
- All required quests done for the week: AI tasks are free until Monday.
- A force skip button on the dashboard, because sometimes the deadline is real.

For quests with photo proof you upload a picture in the dashboard. It is stripped of its location data, stored locally, never sent to a model and not judged.

## What it is not

It is a nudge, not a lock. It works because agents follow instructions and because you are honest with yourself. An MCP server cannot read your real usage limits, so the quest tokens are your own numbers. It is not medical help either.

## Try it

```sh
npm install -g github:weisser-dev/good-habits-mcp#v0.1.0
good-habits init --preset new-year
claude mcp add --scope user good-habits -- good-habits mcp
```

You need Node.js 20 or newer. Codex, Cursor and other MCP clients work too. Everything stays on your machine: no account, no telemetry. There is a [live demo](https://weisser-dev.github.io/good-habits-mcp/) that runs the real rules, and the [repository](https://github.com/weisser-dev/good-habits-mcp) is MIT licensed.
