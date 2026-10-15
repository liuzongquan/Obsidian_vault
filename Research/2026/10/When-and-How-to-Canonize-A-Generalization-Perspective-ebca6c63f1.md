---
title: "When and How to Canonize: A Generalization Perspective"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.11008"
tags: ["Canonization", "泛化理论", "Hilbert曲线"]
---

# When and How to Canonize: A Generalization Perspective

从泛化角度分析canonization方法，证明Hilbert曲线规范化覆盖数多项式增长，优于字典序排序。

[阅读原文](https://arxiv.org/abs/2605.11008)

## 内容

arXiv:2605.11008v3 Announce Type: replace-cross
Abstract: While invariant architectures are standard for processing symmetric data, there is growing interest in achieving invariance by applying group averaging or canonization to non-invariant backbones. However, the theoretical generalization properties of these alternative strategies remain poorly understood. We introduce a theoretical framework to analyze the generalization error of these methods by bounding their covering numbers. We establish a rigorous generalization hierarchy: the error bounds of canonized models are at best equal to the error bounds of structurally invariant and group-averaged models, and at worst equal to the bounds of non-invariant baselines. Furthermore, we show that there exist optimal canonizations which attain the optimal error bounds, and poor canonizations which attain the non-invariant error bounds, and that this depends on the regularity of the canonization. Finally, applying this framework to permutation groups in point cloud processing, we rigorously prove that the covering number of lexicographical sorting grows exponentially with point cloud dimension, whereas Hilbert curve canonization guarantees polynomial growth. This provides the first formal theoretical justification for the empirical success of Hilbert curve serialization in state-of-the-art point cloud architectures. We conclude with experiments that support our theoretical claims.
Code is available at https://github.com/yonatansverdlov/Canonization
