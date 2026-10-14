---
title: "H$^2$SD: Hybrid Hindsight Self-Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.18955"
tags: ["H2SD", "自蒸馏", "RLVR"]
---

# H$^2$SD: Hybrid Hindsight Self-Distillation

提出混合事后自蒸馏H²SD，按轨迹正确性选择教师上下文与更新策略，平均准确率43.33%，超最强基线11.43点。

[阅读原文](https://arxiv.org/abs/2607.18955)

## 内容

arXiv:2607.18955v5 Announce Type: replace-cross
Abstract: Reinforcement learning with verifiable rewards (RLVR) provides reliable outcome supervision for language model reasoning, but scalar trajectory rewards offer limited guidance for token-level credit assignment. Existing self-distillation methods incorporate privileged teacher information through fixed strategies: direct distribution matching may destabilize successful behavior, while magnitude modulation provides limited corrective guidance after failure. We propose Hybrid Hindsight Self-Distillation (H$^2$SD), which adapts both teacher context and update strategy to trajectory correctness. For successful trajectories, the teacher conditions on the verified student response and a rephrasing instruction to rescore the original tokens. These scores modulate reward-derived updates while preserving advantage signs. For failed trajectories, a verified reference hint guides corrective supervision through reverse KL distillation. Across Sudoku, Calcudoku, Arrow Maze, and mathematical reasoning with two Qwen3 models, H$^2$SD achieves an overall average accuracy of 43.33\%, outperforming the strongest baseline by 11.43 percentage points while maintaining stable optimization.
