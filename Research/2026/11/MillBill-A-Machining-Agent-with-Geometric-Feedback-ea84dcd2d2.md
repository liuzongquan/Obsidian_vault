---
title: "MillBill: A Machining Agent with Geometric Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22565"
tags: ["MillBill", "加工编程", "几何反馈"]
---

# MillBill: A Machining Agent with Geometric Feedback

论文提出加工Agent MillBill，将工艺决策与刀路生成、仿真验证分离，用27B模型超越前沿模型方案。

[阅读原文](https://arxiv.org/abs/2611.22565)

## 内容

arXiv:2611.22565v2 Announce Type: replace
Abstract: Turning a CAD model into a machining program requires both process knowledge and geometric precision. Language models can generate such workflows by writing geometry and toolpath code for each part, but this makes numerical execution part of the model's task. We introduce MillBill, an agent that separates machining decisions from their geometric execution and verification. Given a boundary-representation part, stock, and material, a locally hosted, mid-sized open model proposes operations and cutting parameters for indexed three-axis machining. A geometric harness generates toolpaths, simulates material removal, and returns feedback for plan refinement. Setup planning accounts for what the available cutters can physically reach, rather than visibility alone. We evaluate the resulting programs by the fraction of the target surface area within the specified tolerance after simulated machining. With Qwen3.8-27B, MillBill outperforms frontier-model approaches that construct their own geometry and toolpath workflows on the evaluated machining tasks. Code: https://github.com/kulibinai/millbill
