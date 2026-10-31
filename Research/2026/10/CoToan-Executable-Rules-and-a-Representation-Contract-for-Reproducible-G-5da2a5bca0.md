---
title: "CoToan: Executable Rules and a Representation Contract for Reproducible Game AI Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39353"
tags: ["CoToan", "游戏AI", "可复现评估"]
---

# CoToan: Executable Rules and a Representation Contract for Reproducible Game AI Evaluation

为越南数学棋提出可执行规则与表示契约，研究动作语义、时间与胜负配置对可复现评估的影响。

[阅读原文](https://arxiv.org/abs/2610.39353)

## 内容

arXiv:2610.39353v1 Announce Type: new
Abstract: Game AI results are comparable only when different implementations expose the same decision problem. Yet seemingly minor representation choices can silently change that problem by altering action probabilities or collapsing states with different outcomes. We study this issue through CoToan, an executable specification and representation contract for Vietnamese Mathematical Chess connecting the Game Description Language (GDL) with OpenSpiel. The game provides a useful case because a single capture may have multiple arithmetic justifications, while outcomes can depend on scoring rules and a finite playing horizon. CoToan therefore represents actions by their state transitions rather than by arithmetic witnesses, and treats time and victory configuration as part of task identity. Cross-representation tests show agreement in legal actions, successor states, and terminal outcomes across hundreds of sampled and constructed positions, complemented by exhaustive checks of all 32 operator masks and 512 opposing-material subsets. Controlled diagnostics further show that uniform witness-level sampling alters endpoint-action probabilities, while omitting remaining time or victory settings can merge states with different terminal behavior. These results show that action semantics, time, and victory configuration are not merely implementation details. They are part of the experimental task itself and must be represented explicitly for reproducible game AI.
