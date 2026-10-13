---
title: "Are Harnesses Worth the Cost?"
source: "Martin Fowler"
category: "综合"
score: 82
published: "2026-10-13T21:35:00+08:00"
link: "https://martinfowler.com/articles/are-harnesses-worth-the-cost.html"
tags: ["行为Harness", "GPT-6 Luna", "成本优化模型"]
---

# Are Harnesses Worth the Cost?

Naresh Jain对比有无行为harness下编码智能体建同一API服务的表现：GPT-6 Luna无harness仅成功3/10，加harness后10/10且单次成本比GPT-6 Sol低33%。

[阅读原文](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html)

## 内容

[![](https://martinfowler.com/articles/exploring-gen-ai/donkey-card.png)](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html)

**Naresh Jain** compares coding agents building the same
API service with and without a behavioral harness. A frontier model, GPT-6
Sol, passed every external evaluation either way. But a cost-optimized
model, GPT-6 Luna, succeeded in only 3 of 10 unharnessed runs and all 10
with the harness. While adding the harness increased token usage and
runtime for Luna, the harnessed Luna runs achieved the same 10-for-10
reliability as GPT-6 Sol while costing 33% less per run ($0.273 vs
$0.406). This experiment suggests a behavioral harness might be a
practical way to get dependable results from smaller, cost-optimized
models.

[more…](https://martinfowler.com/articles/are-harnesses-worth-the-cost.html)
