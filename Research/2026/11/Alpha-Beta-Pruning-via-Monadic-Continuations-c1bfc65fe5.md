---
title: "Alpha-Beta Pruning via Monadic Continuations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32320"
tags: ["Alpha-Beta", "单子", "博弈搜索"]
---

# Alpha-Beta Pruning via Monadic Continuations

用延续单子与读者单子给出Alpha-Beta剪枝的单子化形式，并证明与穷举极小极大一致。

[阅读原文](https://arxiv.org/abs/2611.32320)

## 内容

arXiv:2611.32320v1 Announce Type: new
Abstract: Alpha-beta pruning is a fundamental technique in game-playing AI, enabling efficient minimax search by avoiding the exploration of branches that cannot affect the optimal decision. We present a monadic formulation of alpha-beta pruning based on the combination of the continuation monad and the reader monad. Unlike previous approaches that encode alpha-beta bounds into the types of available moves, our construction records these bounds within monadic outcomes, leaving the move types unchanged. We further show that the ordinary continuation monad suffices to compute not only optimal outcomes but also optimal plays, by extending the outcome type to include the corresponding sequences of moves. This provides an alternative to generalisations of the continuation monad proposed to address the inefficiencies associated with the selection monad in alpha-beta search. We illustrate our approach with an implementation of Tic-Tac-Toe, observing a 39-fold reduction in the number of plays evaluated, compared with exhaustive search, in computing an optimal play. Finally, we formally establish the correctness of our construction by proving that the monadic alpha-beta search computes the same optimal outcomes and plays as exhaustive minimax search. Our results demonstrate how a foundational algorithm in AI can be expressed and verified using standard monadic abstractions, providing a basis for further development of compositional approaches to adversarial search.
