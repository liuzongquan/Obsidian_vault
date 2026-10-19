---
title: "Redesigning source control at Anthropic"
source: "Claude Blog"
category: "AI"
score: 82
published: "2026-10-19T08:00:00+08:00"
link: "https://www.anthropic.com/engineering/redesigning-source-control"
tags: ["Anthropic", "Scion", "版本控制"]
---

# Redesigning source control at Anthropic

Anthropic 工程博客介绍自研版本控制系统 Scion，为常在线 Agent 设计，五个月内将日合并量从 2500 提升到 3 万以上并迁离 git。

[阅读原文](https://www.anthropic.com/engineering/redesigning-source-control)

## 内容

As merges to Anthropic's monorepo grew from about 2,500 to more than 30,000 a day, source control became the biggest development bottleneck. Here is how the team built Scion, an in-house version control system designed for always-online agents, and migrated off git in five months.
