---
title: "Show HN: I gave my AI Agents Production backed Memory"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 60
published: "2026-11-28T03:58:45+08:00"
link: "https://news.ycombinator.com/item?id=50671006"
tags: ["Codela", "Agent记忆", "部署监控"]
---

# Show HN: I gave my AI Agents Production backed Memory

开发者展示Codela，通过生产环境监控结果让编码Agent从线上故障中学习。

[阅读原文](https://news.ycombinator.com/item?id=50671006)

## 内容

Hi HN, I’m building Codela to help coding agents learn from what happens after their code ships.
I realized that my AI agent writes a change, the tests pass, and it gets deployed. Then in production a problem happens, I fix it, but what it did wrong and why never reaches the agent, so futures session usually make the same mistake.

So I built Codela which checks every deploy against how my app actually behaves in production (via my monitoring tool signoz) , learns from the ones that broke it, and teaches my agents so they don’t repeat the mistake.

Would love any feedback on this, thanks!

---

Comments URL: <https://news.ycombinator.com/item?id=50671006>

Points: 1

# Comments: 0
