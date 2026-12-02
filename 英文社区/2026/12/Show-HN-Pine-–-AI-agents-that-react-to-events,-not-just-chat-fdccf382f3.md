---
title: "Show HN: Pine – AI agents that react to events, not just chat"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 70
published: "2026-12-03T01:01:34+08:00"
link: "https://news.ycombinator.com/item?id=50731924"
tags: ["Pine", "事件驱动Agent", "开源MIT"]
---

# Show HN: Pine – AI agents that react to events, not just chat

Show HN开源项目Pine让AI Agent响应webhook、MQTT、文件、定时等事件而非单纯对话。

[阅读原文](https://news.ycombinator.com/item?id=50731924)

## 内容

Hi HN, I make pine. I needed a harness that is good with automation and code. I did try Openclaw before, Hermes, lots of things. But none could truly automate in an intuitive manner. If i tell Openclaw "please watch my door cam for suspicious behaviour", or "watch my scanner, for every scan extract payment details and fill out a wise payment" --- the thing would just write a bunch of broken services that are bolted on. I needed something where the LLM sits inside a true event feedback loop.

Pine runs AI agents that react to events: webhooks (github etc), mqtt, files, folders, schedules, web sockets, mail, device events, mac's battery
running low, etc.

You give each agent a job (coder, ops, finance...) and wire events to it, for example "when CI fails on GitHub, hand the run to coder".

It has a TUI for servers, and a a desktop app <https://x.com/0xca0a/status/2128168757915009149>

It's MIT and runs on macOS, Windows and Linux,
or npm install -g @pmndre/pine).

Happy to answer questions about how it works.

---

PS some examples:

wiring in decision models (JEV) and turning telegram into an 8-ball: <https://x.com/0xca0a/status/2125998710702100917>

letting an agent create its own UI (a tictactow game) to which it responds (websocket events) <https://x.com/0xca0a/status/2122785920063541747>

building an agent that uses door cam footage to learn who we are and that responds to suspicious behavour: <https://x.com/0xca0a/status/2122720032153309433>

---

Comments URL: <https://news.ycombinator.com/item?id=50731924>

Points: 2

# Comments: 0
