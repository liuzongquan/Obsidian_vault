---
title: "One Model, Two Roles: Emergent Specialization in a Shared Recurrent Transformer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.17811"
tags: ["AIR", "权重共享", "状态分化"]
---

# One Model, Two Roles: Emergent Specialization in a Shared Recurrent Transformer

共享权重的双状态循环Transformer在数独与迷宫任务中自发分化出承诺态与保留不确定性态。

[阅读原文](https://arxiv.org/abs/2605.17811)

## 内容

arXiv:2605.17811v2 Announce Type: replace-cross
Abstract: Can a shared-weight recurrent Transformer---one that repeatedly applies the same Transformer to update evolving latent states---develop distinct internal roles without being partitioned into separate modules? We study this in Asymmetric Input Recurrence (AIR), a minimal two-state reasoning architecture in which the same Transformer model is reused for both updates (per literature, L and H) and the only built-in difference in the update rule is that the encoded input is injected during L-updates but not H-updates. Across Sudoku-Extreme and Maze, decoded rollouts reveal a consistent split: $z\_H$ behaves like a fully committed proposal state, whereas $z\_L$ retains local uncertainty and shifting intermediate structure. Freeze interventions provide evidence of dynamical dependence between the two states, with responses that vary across tasks, intervention directions, and seeds. Ablations show that to induce specialization, the shared model needs to be able to tell the two update types apart, either from input injection asymmetry or from a separate level token. Mechanistically, attention analysis shows that L-updates are consistently more local than H-updates in both Sudoku and Maze. Together, these results show that, in a two-state recurrent setting, a clear state-identity signal can induce stable, related functional roles inside a shared-parameter recurrent Transformer. Code is available at https://github.com/juchengshen/air.
