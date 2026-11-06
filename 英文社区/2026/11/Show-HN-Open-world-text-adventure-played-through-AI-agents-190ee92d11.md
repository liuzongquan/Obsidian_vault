---
title: "Show HN: Open-world text adventure played through AI agents"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 64
published: "2026-11-06T07:04:45+08:00"
link: "https://news.ycombinator.com/item?id=50385803"
tags: ["MCP", "文字冒险游戏"]
---

# Show HN: Open-world text adventure played through AI agents

作者用MCP构建开放世界文字冒险游戏Eremoterra，世界由Rust进程与RocksDB驱动。

[阅读原文](https://news.ycombinator.com/item?id=50385803)

## 内容

Hey HN,

I am building Eremoterra, this experiment of trying to make a game out of an MCP (to learn MCP stuff, but also had a lot fun designing the game).

You play in your own agent. The server returns a fact sheet for the place you are. The world is like real Earth, but empty (until the players start to arrive) and only the natural wold (as humanity never existed).

The agent narrates the sheet and can write what you confirm in a sort of lore book, typed events and fixed templates, so the model cannot become the source of truth. I added some NPCs that, i hope, bring some interesting emergent behaviour. Within the game there are also "journeys", which is more like traditional text adventures of trying to find something and bringing it home.

The world is one Rust process and one RocksDB. The Earth is 233,280,000 parcels of one arcminute. Geography is a memory-mapped atlas of about 1.9 GB, built from public natural-state data. Light, weather, and tide are a function of that atlas, the coordinates, and the clock. The world game runs the real time clock.

I would love to have some beta testers for it.

<https://eremoterra.com>

---

Comments URL: <https://news.ycombinator.com/item?id=50385803>

Points: 1

# Comments: 0
