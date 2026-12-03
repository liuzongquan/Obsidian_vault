---
title: "Horizontal Models, Vertical Systems: A Position on Where Domain Knowledge Belongs in Enterprise Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02555"
tags: ["企业Agent", "领域知识", "位置论文"]
---

# Horizontal Models, Vertical Systems: A Position on Where Domain Knowledge Belongs in Enterprise Agents

立场论文主张领域知识应放进工具与流程代码，前沿模型通用Agent成本高6.9倍且无明显收益。

[阅读原文](https://arxiv.org/abs/2612.02555)

## 内容

arXiv:2612.02555v1 Announce Type: cross
Abstract: Enterprises increasingly build agents for specialised domains on top of general-purpose (horizontal) models. We argue that domain knowledge belongs in two places: tools that give the model the domain's curated patterns, validator and runtime, which make artifacts acceptable, and code that controls the flow of work, which makes acceptable artifacts cheap and fast to produce with smaller models. We test the position on a proprietary integration-pipeline language. A frontier model run as a general agent with the domain's tools showed no detectable difference in execution-based acceptance from a scaffolded agentic builder on a mid-tier and a small model on 32 held-out cases (-4.7 pp [-14.1; 1.6]), at 6.9 times the cost and 2.2 times the build time; at the mid-tier model's price per token the cost ratio would be 3.5. We set this comparison beside published evidence from 2025 and 2026, including results that conflict with it, describe the components of a vertical system, discuss where the position may not hold, and state two hypotheses and a factorial design that would test them.
