---
title: "EvoWeave: Composing Reusable Agent Experience through Operation Level Graphs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19381"
tags: ["EvoWeave", "经验记忆", "操作图"]
---

# EvoWeave: Composing Reusable Agent Experience through Operation Level Graphs

以操作级图表示可复用经验，AppWorld Normal/Challenge 目标完成率较无记忆基线提升 6.99/4.99 点。

[阅读原文](https://arxiv.org/abs/2610.19381)

## 内容

arXiv:2610.19381v1 Announce Type: new
Abstract: Different tasks often require interactive agents to perform similar operations at intermediate steps. Retrieving an entire past workflow can introduce irrelevant steps, whereas retrieving isolated operations can discard the dependencies needed to reuse them. We introduce EvoWeave, a framework for experience memory that represents abstract states as nodes and reusable operations as directed edges with input and output contracts, provenance, and capability references. A planner decomposes the current task into a dependency graph; operation retrieval and bounded directed search then assemble relevant experience fragments. An execution agent can inspect these fragments and their referenced capabilities, while reflection separates concrete execution evidence from reusable abstractions. We study the framework across four benchmarks, five evaluation settings, and three language model backbones. Across backbones, AppWorld Normal and Challenge task goal completion average 51.91 and 27.99, respectively, exceeding the baseline without memory by 6.99 and 4.99 percentage points. An AppWorld ablation associates directed connections with an additional improvement of 2.08 points over independent operation cards. The results motivate composition of reusable operations while exposing tradeoffs in retrieval overhead and conditions for valid reuse.
