---
title: "Fast Statistical Rates for Flow Matching without Curvature Assumptions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.20250"
tags: ["流匹配", "样本复杂度", "统计速率"]
---

# Fast Statistical Rates for Flow Matching without Curvature Assumptions

证明平方损失流匹配在无曲率假设下达到O(ε^-2)样本复杂度，优于此前的O(ε^-4)。

[阅读原文](https://arxiv.org/abs/2601.20250)

## 内容

arXiv:2601.20250v3 Announce Type: replace-cross
Abstract: Flow-based generative models have emerged as an efficient alternative to diffusion models. We study the sample complexity of learning a target distribution in Wasserstein distance via flow matching, which learns a velocity field transporting a base distribution to the target. Under exact empirical risk minimization over a fixed network class and standard assumptions on the architecture and data distribution, we show that any squared-loss flow-matching variant including rectified flow with bounded derivatives achieves $\widetilde{O}(\varepsilon^{-2})$ sample complexity for the statistical term with the Wasserstein guarantee taking the form $W\_2 \le K(\varepsilon + C\varepsilon\_{app})$, where $\varepsilon\_{app}$ is the approximation error of the network class. This improves upon existing $\widetilde{O}(\varepsilon^{-4})$ guarantees and does not require the Polyak--Lojasiewicz condition in the statistical analysis. Instead, we exploit a structural property of the squared-loss objective - it induces an approximate Bernstein condition that directly ties the variance of the excess loss to the excess risk up to additive approximation-error. This condition enables a localized Rademacher complexity analysis yielding fast $O(1/n)$ rates. The flow-matching schedule enters the leading statistical prefactor through the Lipschitz constant of the pointwise loss, which we characterize explicitly for standard schedules.
