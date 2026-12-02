---
title: "Show HN: Kuriko – AI-built internal tools in your cloud with SSO, RBAC and RLS"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 72
published: "2026-12-02T23:11:55+08:00"
link: "https://news.ycombinator.com/item?id=50730064"
tags: ["Kuriko", "内部工具", "MCP"]
---

# Show HN: Kuriko – AI-built internal tools in your cloud with SSO, RBAC and RLS

Kuriko 开源平台托管并维护非技术人员用 AI 生成的内部分工具，提供 SSO、RBAC、行级权限与审计回滚。

[阅读原文](https://news.ycombinator.com/item?id=50730064)

## 内容

Hey, I'm Nikhil, currently building from London! I'm building Kuriko after I sold my first startup and thought back to what was most annoying when non-technical people on my team started building their own tools with AI.

The thing we suffered from back then was how much time we spent being shoehorned into a product's feature set that someone else designed. It never quite did what people needed it to. Towards the end of my time there, most of my day was spent building connections between these things, and saying no to someone vibe coding a random internal tool that I knew would be shared and then only used for a week. It got me thinking: what's actually wrong with people doing that?

That lead me to start Kuriko, it's an Apache 2.0 licensed platform that hosts and auto-maintains the internal tools non-technical people build. People keep building where they already do (Claude Code, Codex, Lovable) and connect to Kuriko over MCP. The platform team sets it up once in their own cloud and manages it the way they manage everything else: SSO for sign-in, and a policy.yaml in a repo for who can read which data, with field masking and row rules. Data access follows whoever is viewing a tool, not whoever built it, and it's collaborative for those who know what they need the tool to do.

The two sides stay separate. A tool never holds a secret. It runs as a cloud identity with no permissions and reaches data only through a gateway which is the one service cloud IAM lets read the secret manager. Each tool is it's won sandbox and deploys are revisions, so a bad one rolls back automatically.

There's a tonne more info in the repo if interested!

Right now it's Google Cloud only. AWS and Azure support is next, and the rest of what's planned is in the repo's issues. Open to ideas and contributions!!

---

Comments URL: <https://news.ycombinator.com/item?id=50730064>

Points: 1

# Comments: 0
