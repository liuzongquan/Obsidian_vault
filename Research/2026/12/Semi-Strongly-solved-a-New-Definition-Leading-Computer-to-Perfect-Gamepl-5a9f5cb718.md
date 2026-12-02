---
title: "Semi-Strongly solved: a New Definition Leading Computer to Perfect Gameplay"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.01029"
tags: ["半强求解", "alpha-beta", "黑白棋"]
---

# Semi-Strongly solved: a New Definition Leading Computer to Perfect Gameplay

提出半强求解定义与重开式alpha-beta框架，在6x6黑白棋构建半强解，7x6四子棋认证覆盖减少9074倍。

[阅读原文](https://arxiv.org/abs/2411.01029)

## 内容

arXiv:2411.01029v3 Announce Type: replace
Abstract: Strong solving certifies optimal play from every reachable position, but its state-space coverage can be prohibitive. Weak solving establishes the initial value and a strategy that guarantees it against arbitrary replies; it need not determine exact values or locally optimal responses at every position reached after an opponent's mistakes. We introduce semi-strong solving, which certifies exact values and canonical optimal moves on a region $R$: positions reachable when one fixed player follows a canonical optimal policy throughout play and the opponent may move arbitrarily, taking the union over both player orientations. A fixed tie-breaking rule specifies the canonical policy. Our reopening alpha-beta framework extends alpha-beta/PVS with explicit value and move-coverage obligations. Under ideal move ordering on a uniform game tree, it visits $O(d b^{d/2})$ nodes for fixed branching factor $b$ and move depth $d$, including auxiliary proof work. For $6\times6$ Othello, we construct a semi-strong solution artifact, whereas an attempted exhaustive enumeration exceeds $4\times10^{12}$ positions before exhausting storage. For $7\times6$ Connect Four, an experiment using an existing strong solution as an exact-value oracle yields a semi-strong certification structure with 9,074 times fewer positions than the published rule-reachable baseline under matched counting conventions. This ratio measures structural coverage under oracle ordering, not end-to-end computation. Semi-strong solving provides exact local play within a specified region while making the additional certification cost explicit.
