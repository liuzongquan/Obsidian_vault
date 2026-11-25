---
title: "Taxi: Analyzing Agents at (Real) Scale"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31457"
tags: ["Taxi", "Agent调试", "聚类分析"]
---

# Taxi: Analyzing Agents at (Real) Scale

Taxi系统用于大规模调试、聚类和监控Agent，可扩展到数百万步骤。

[阅读原文](https://arxiv.org/abs/2611.31457)

## 内容

arXiv:2611.31457v1 Announce Type: new
Abstract: In this technical report, we present Taxi -- a system for debugging, clustering, and monitoring agents at scale. Taxi scales to millions of steps efficiently. This is made possible by a combination of scalable analysis methods. Taxi relies primarily on clustering to generate a taxonomy over steps for a structured overview of the data, and provides full SQL access for engineers and automated agents to ask complex questions. Clustering and querying are best used together in a hybrid pipeline guided by a coding agent. Taxi also includes an experimental integration of Jev-style decision models: models that map state and bounded questions directly to typed, probabilistic decisions. They add low-cost semantic routing and evaluation where embeddings or literal queries alone are insufficient. In addition, Taxi provides an extensible ecosystem, including built-in evaluators and daily reports. To accommodate growth, Taxi is designed to be modular, hackable, and easy to plug-and-play for individuals and teams.
