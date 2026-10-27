---
title: "How Anthropic Redesigned Source Control for AI-Driven Development"
source: "InfoQ"
category: "人工智能"
score: 72
published: "2026-10-27T19:25:00+08:00"
link: "https://www.infoq.com/news/2026/10/anthropic-source-control/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
tags: ["Anthropic", "Scion", "源码管理"]
---

# How Anthropic Redesigned Source Control for AI-Driven Development

InfoQ报道Anthropic将monorepo从Git迁移至自研Scion源码管理系统，改由服务端处理以适配Agent与CI负载。

[阅读原文](https://www.infoq.com/news/2026/10/anthropic-source-control/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global)

## 内容

![](https://res.infoq.com/news/2026/10/anthropic-source-control/en/headerimage/scion-architecture-header-1792669549048.jpeg)

Anthropic recently detailed how it migrated its monorepo from Git to Scion. Scion is a source control system that moves repository operations to the server side and uses content-addressed storage and tiered caches for agent and CI workloads. The design sacrifices offline independence for less local data and shared infrastructure.

*By Eran Stiller*
