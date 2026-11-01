---
title: "Show HN: Building an AI Traffic Guardrail(kilasec)"
source: "Hacker News · AI（hnrss 第三方聚合）"
category: "英文社区"
score: 70
published: "2026-11-02T05:37:05+08:00"
link: "https://news.ycombinator.com/item?id=50330158"
tags: ["kilasec", "AI网关", "PII脱敏"]
---

# Show HN: Building an AI Traffic Guardrail(kilasec)

开发者发布kilasec AI流量护栏，可执行策略、脱敏PII与API密钥，并在破坏性操作执行前拦截。

[阅读原文](https://news.ycombinator.com/item?id=50330158)

## 内容

Show HN: An AI traffic guardrail

Building something based on 2 decades of support experience.

It's a guardrail for AI traffic where you can apply policies, redact PII and API keys, set model destinations, catch destructive actions before execution, etc.

The whole thing is built with Claude and can also be configured and troubleshot via Claude/AI tools (it acts as an MCP server).

It acts as a proxy for AI traffic. All you need is a Linux box (the Collector, where policy rules are applied) and a client app installed on the machine generating AI traffic to forward selected requests to it.

Everything is visible in the UI. Lots of customization, with user experience kept in mind throughout.

Happy to answer any questions!

---

Comments URL: <https://news.ycombinator.com/item?id=50330158>

Points: 1

# Comments: 0
