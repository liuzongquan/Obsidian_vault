---
title: "PEARL: Process-Experience Aware Reinforcement Learning for Multi-Turn Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14636"
tags: ["PEARL", "多轮智能体", "信用分配"]
---

# PEARL: Process-Experience Aware Reinforcement Learning for Multi-Turn Agents

提出PEARL强化学习框架，通过定位分支分歧改善多轮智能体局部信用分配，ALFWorld达97.9%。

[阅读原文](https://arxiv.org/abs/2610.14636)

## 内容

arXiv:2610.14636v1 Announce Type: new
Abstract: Terminal rewards make multi-turn agents trainable without step-level annotations, but group-relative advantages provide little guidance about which intermediate decisions to adjust. Failed trajectories also contain reasonable actions, while unfavorable decision patterns can recur as training proceeds. We introduce PEARL (Process-Experience Aware Reinforcement Learning), which improves local credit assignment without an additional critic. Given two continuations from the same history with different outcomes, PEARL locates their first divergence and builds a feature representation of each branch's local decision. It clusters these decision features in recent failure and success memories to identify recurring local patterns. Using this pattern memory, PEARL selectively strengthens negative advantages at lower-reward decisions, while leaving positive advantages and the base policy optimizer unchanged. On AppWorld, PEARL improves over ARPO on Normal and Challenge tasks at both 4B and 8B scales. On ALFWorld, it achieves 97.9% mean success at 4B, 2.7 points above the strongest baseline, while remaining competitive at 8B. Ablations of shaping location, success-bank filtering, and memory window support the value of selective, recurring-pattern-based updates.
