---
title: "Does LinUCB Need Valid Confidence Sets?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04641"
tags: ["LinUCB", "遗憾界", "置信集"]
---

# Does LinUCB Need Valid Confidence Sets?

证明在平滑强凸动作集下LinUCB用任意固定置信宽度仍保持次线性遗憾，且界优于经典结果√logT倍。

[阅读原文](https://arxiv.org/abs/2611.04641)

## 内容

arXiv:2611.04641v1 Announce Type: cross
Abstract: We show that replacing LinUCB's usual confidence width $\beta$ by any fixed $\alpha>0$ preserves sublinear regret when the action set is $M$-smooth and $m$-strongly convex. Our high-probability regret bound for this generalisation, $\alpha$-LinUCB, establishes that valid confidence sets are not necessary for the success of LinUCB. We identify the mechanism behind this result: action-set curvature drives $\alpha$-LinUCB to explore every direction, even when optimism is not guaranteed. To analyse this mechanism, we introduce a logarithmically capped spectral potential that, unlike the standard log-determinant potential, caps contributions from well-explored directions. This yields lower bounds on the smallest eigenvalue of the design matrix. At the standard confidence width $\alpha=\beta\asymp\sqrt{d\log T}$, our $T$-round regret bound in $d$ dimensions is $O\bigl(\frac{M}{m}d\sqrt{T\log T}\bigr)$, up to iterated-logarithmic factors, improving the horizon dependence of the classical LinUCB guarantee by a factor of $\sqrt{\log T}$.
