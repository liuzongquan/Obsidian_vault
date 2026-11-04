---
title: "The Algorithm Is Not the Behavior: Learned Priors Override Look-Ahead in a Chess-Playing Neural Network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.21380"
tags: ["Leela Chess", "先验覆盖", "机制解释"]
---

# The Algorithm Is Not the Behavior: Learned Priors Override Look-Ahead in a Chess-Playing Neural Network

在Leela Chess Zero中发现正确解法已算出却被后期层安全偏好覆盖，反向引导可恢复71.7%谜题。

[阅读原文](https://arxiv.org/abs/2508.21380)

## 内容

arXiv:2508.21380v5 Announce Type: replace-cross
Abstract: Recent mechanistic work has uncovered learned algorithms within neural networks, from modular arithmetic to search and planning in game-playing agents. But does algorithmic structure guarantee algorithmic behavior? We investigate this in Leela Chess Zero, the strongest neural chess engine, where prior work identified learned look-ahead. By extending the logit lens to its move-selecting policy network, we discover that correct puzzle solutions--including immediate checkmates--often appear in intermediate layers but are systematically overridden in the final output, a phenomenon we term "forgotten puzzles". Replicating prior analyses on these positions, we find that look-ahead operates normally--future moves of the correct continuation are represented, causally important, and linearly decodable--ruling out a failure of the algorithm. Instead, late layers increasingly shift toward safe play over aggression. To test whether this shift drives the override, we steer the model against these preferences and recover 71.7% of forgotten puzzles, providing causal evidence that safety priors override algorithmically computed solutions. These findings show that algorithmic structure does not guarantee algorithmic behavior: a model can internally solve a problem and still output the wrong answer.
