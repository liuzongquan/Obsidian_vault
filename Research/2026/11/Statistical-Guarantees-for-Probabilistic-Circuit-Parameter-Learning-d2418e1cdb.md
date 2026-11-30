---
title: "Statistical Guarantees for Probabilistic Circuit Parameter Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35434"
tags: ["概率电路", "样本复杂度", "PAC学习"]
---

# Statistical Guarantees for Probabilistic Circuit Parameter Learning

论文给出概率电路参数学习的样本复杂度下界与匹配上界，并证明可分解PC是PAC可学习的。

[阅读原文](https://arxiv.org/abs/2611.35434)

## 内容

arXiv:2611.35434v1 Announce Type: new
Abstract: Probabilistic circuits (PCs) are a powerful class of models that balance both expressivity and tractable inference. The expressive efficiency of PC classes has been studied extensively in the exact case and, although to a lesser degree, the approximate case. However, these results are mainly concerned with the theoretical ability of circuits to compactly represent functions. Statistical guarantees, such as sample complexity, for learning PCs has remained largely unexplored. In this paper, we first prove a lower bound, linear in the size of the PC, on the number of samples needed for any learning algorithm to guarantee bounded statistical distance (Hellinger, reverse Kullback-Leibler, or total variation) with high probability. Next, for learning the parameters of deterministic and decomposable PCs under known structure, we also show a matching upper bound on the number of samples in the case of the Hellinger distance and reverse KL divergence. Dropping determinism, we use a tournament-based approach to provide an upper bound, proving that decomposable PCs are PAC learnable. Lastly, removing the known-structure assumption, we provide an instance-specific statistical upper bound on the total variation distance using the empirical estimator.
