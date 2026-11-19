---
title: "Show HN: Purple Flow – AI-first n8n alternative, 10k+ workflows on 512MB"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 72
published: "2026-11-19T21:57:14+08:00"
link: "https://news.ycombinator.com/item?id=50560170"
tags: ["Purple Flow", "n8n替代", "Elixir"]
---

# Show HN: Purple Flow – AI-first n8n alternative, 10k+ workflows on 512MB

开发者用Elixir开源Purple Flow，称1万并发工作流3秒完成、占用约330MB内存，为n8n替代方案。

[阅读原文](https://news.ycombinator.com/item?id=50560170)

## 内容

Hey all!
I ran into a wall with n8n - hard and expensive to scale, limited streaming, heavy MCP is confusing for agents.

That scaling was becoming more and more critical as I was beginning to build agentic swarms.
So I built my own alternative with Elixir and Beam. Been using it in production for almost 2 months.

It connects my agent to multiple databases, sandboxes, and APIs.
I've even migrated over my most used n8n workflows without a hiccup.

I ran some benchmarks and 10,000 concurrent workflows executed in 3 seconds and cost about 330MB of ram (listed as 512 in the case study). Equivalent workflows in n8n took 2GB of ram to run 100. It's roughly 200x the memory efficiency of the usual Node/Python stacks. And while you don't edit the workflows yourself visually, you can see and manage them through a UI, along with credentials that the agent never sees.

The workflows themselves are pure TOML. Not as easy as dragging node connectors. But the idea is that AI creates the flows and you can easily understand them.

This isn't a shaky demo. I'm using it as my daily driver to create complex multi-agent personas, run research and info gathering swarms, and whatever else my agent needs to get its job done. (it's built more than 70 so far)

I have a live working demo on my website that was built by an agent using Purple Flow to connect to my server. The demo itself lets an agent using Purple Flow access live (Adventure Works) data and generate reports, documents, and slides on demand. My agent and I built it in an afternoon. It runs on a lightweight model (to save money for a public demo) with very few hiccups.

- Repo: <https://github.com/leetheguy/purple_flow>
- Discord, benchmarks, and demo links in the repo.

---

Comments URL: <https://news.ycombinator.com/item?id=50560170>

Points: 4

# Comments: 1
