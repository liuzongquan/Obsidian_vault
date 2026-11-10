---
title: "Agent Self-Improvement with Frozen Weights: The Added Value and Limits of Failure Traces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11342"
tags: ["失败轨迹", "冻结权重", "智能体自改进"]
---

# Agent Self-Improvement with Frozen Weights: The Added Value and Limits of Failure Traces

在冻结9B模型上测试利用失败轨迹改进harness，客服决策准确率提升4.0个百分点，但完整对话场景未见收益。

[阅读原文](https://arxiv.org/abs/2611.11342)

## 内容

arXiv:2611.11342v1 Announce Type: cross
Abstract: We evaluate whether an AI agent's harness, the notes around its model, can learn from the agent's failure traces beyond a matched search that never sees them. It can, but less than it looks. We tested an open 9-billion-parameter model with fixed weights; a larger teacher model wrote its notes. On generated customer-service decisions, where both note writers were told the target rules, notes based on the agent's mistakes improved accuracy by 4.0 percentage points over notes from the same process with the mistakes withheld. That process alone, trying and keeping better-scoring notes, reached about 60% of the total improvement. In full customer-service conversations the same notes showed no demonstrated improvement. Separately, a strict screen of single lessons admitted two customer-service lessons, still awaiting tests on new data, and one tool-use lesson, written without seeing the agent's mistakes, which showed no demonstrated gain on new tool-use tasks. A neutral note with no procedure scored higher than the learned lessons (exploratory). A blind audit judged 146 of 240 tool-use test items defective.
