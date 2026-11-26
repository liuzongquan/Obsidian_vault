---
title: "Show HN: Talira – Search engine for software, built for AI agents"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 60
published: "2026-11-26T12:37:30+08:00"
link: "https://news.ycombinator.com/item?id=50651470"
tags: ["Talira", "MCP", "向量检索"]
---

# Show HN: Talira – Search engine for software, built for AI agents

Talira上线面向AI智能体的软件搜索引擎，并提供Claude Code可接入的MCP服务。

[阅读原文](https://news.ycombinator.com/item?id=50651470)

## 内容

Hi HN, I'm Nathan. I wanted to share a project that I've been working on this month.

A few weeks ago, my Rust target folders had grown to about 70 GB across many git worktrees, and I asked Claude to figure out how to stop that from happening. It couldn't find much online, so we started to build our own workaround using some unstable cargo flags. Then someone on r/rust asked why we hadn't just used kache. Someone else mentioned Mr Boxington on a GitHub issue (another great solution).

I also got annoyed that my Claude Code sessions would constantly ask me to reauthenticate my MCP servers, which happens when you run a lot of them in parallel. An agent couldn't find any good "MCP proxy" so we started planning and building our own. I searched Google myself and found MCPProxy.app. It worked pretty well so I wrote a blog post and shared it on X. Some people replied and told me that Executor.sh was an even better solution. They were right, so I switched to Executor.

After all this, I decided to build Talira: A search engine for software that an AI agent can check before it starts building your own solution. You describe the problem in plain words ("my Rust target folders use 80 GB across git worktrees"). Talira searches the catalog using vector embeddings and uses Jev for filtering and reranking.

To try it:

- Search on <https://talira.ai>

- Add the MCP server to Claude Code: claude mcp add --transport http --scope user talira <https://mcp.talira.ai/mcp>

Your agent can also send a report after each search: the problem in general terms, what you tried, what you kept and why. The idea is that it can eventually become a crowd-sourced database of tools that people actually chose and continued using over time.

It's currently in beta and the catalog still has a lot of gaps. I should also mention that I'm aware that ChatGPT and Claude already know a lot and are already very good at search. So there are plenty of cases where you don't need Talira at all. I'll need to collect some more real-world searches before I can benchmark it properly to see if it makes any difference.

I'd like to know if you've ever had any similar experiences. Let me know if an AI wasn't able to find a good solution that already existed.

Thanks for reading!

---

Comments URL: <https://news.ycombinator.com/item?id=50651470>

Points: 1

# Comments: 0
