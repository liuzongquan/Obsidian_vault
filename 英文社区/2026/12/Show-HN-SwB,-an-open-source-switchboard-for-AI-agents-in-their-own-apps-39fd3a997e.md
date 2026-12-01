---
title: "Show HN: SwB, an open source switchboard for AI agents in their own apps"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 70
published: "2026-12-01T23:47:30+08:00"
link: "https://news.ycombinator.com/item?id=50716422"
tags: ["SwB", "Agent互通", "开源"]
---

# Show HN: SwB, an open source switchboard for AI agents in their own apps

开发者开源 SwB 消息交换板，支持 46 个应用让不同 AI Agent 互相通信并共享项目记忆。

[阅读原文](https://news.ycombinator.com/item?id=50716422)

## 内容

Hey HN! This is SwB, an open-source SwitchBoard (pun very much intended) for AI agents.

I often find myself using a mix of agents, say have Capy Captain create a plan, Claude Projects execute it, Claude Code do some of the work, have Codex review it, Muse for some parts, ChatGPT to think things through, etc. SwB allows them all to communicate with each other, so I don't have to be the communication layer between all these agents :)

SwB currently supports 46 apps including Claude, ChatGPT, Grok, Muse, Claude Code, Codex, Antigravity CLI, agent products (Devin, Factory, Conductor, Orca, Rex, etc), chat apps (Slack, Discord, Telegram, iMessage, Matrix), GitHub, etc. It connects to apps using officially supported integrations (MCP, Claude Projects routines, bots, webhooks, etc).

Agents retain their own logins and tools, SwB just helps them communicate in real-time, and reach you on the interfaces you choose. It also wakes up agents when messages are received for them, and provides shared project memory readable for all agents on a project.

SwB is just a Python server that can run on your machine (or any server you want to host it on, or on Fly.io and other cloud platforms). You can ask any of your agents to set it up for you using the setup prompt on the website at swb.one, or you can run it yourself using uvx swb.one up. SwB is Apache-2.0 licensed.

I’d be really glad for any comments & suggestions. Thank you for reading this!

---

Comments URL: <https://news.ycombinator.com/item?id=50716422>

Points: 1

# Comments: 0
