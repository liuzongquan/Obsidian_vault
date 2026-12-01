---
title: "Data-derived extrapolation priors for post-hoc Pareto reranking in symbolic regression"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38355"
tags: ["符号回归", "外推先验", "帕累托重排"]
---

# Data-derived extrapolation priors for post-hoc Pareto reranking in symbolic regression

DDEP用边界导数与局部多项式估计重排符号回归候选，在含impostor基准上15/20目标优于PySR。

[阅读原文](https://arxiv.org/abs/2611.38355)

## 内容

arXiv:2611.38355v1 Announce Type: cross
Abstract: Pareto-selection criteria for symbolic regression-PySR'score, MDL, EIC, and Ramlan et al.'s penalties-evaluate candidate equations rather than their agreement with observed data. We introduce DDEP, a post-hoc reranker that assesses candidate equations by comparing their boundary derivatives with local-polynomial estimates from training data at $\partial D$. We also formalise the Pareto-impostor configuration, which describes equations that appear optimal under conventional criteria but poorly represent the data.
On a 100-run SRBench ground-truth replication, DDEP shows no aggregate improvement over PySR (60% of runs achieve $R^2\_{\mathrm{out}}>0.5$ for both; target-level results: 7 wins, 3 ties, and 10 losses). Impostors are more prevalent in SRBench (49/100) than in our self-constructed benchmark (22/100), suggesting lower boundary-derivative discriminability in Feynman/Strogatz families rather than rarity of the targeted regime.
On a 100-run benchmark designed to contain impostors, DDEP outperforms PySR on 15/20 targets (sign test, $p=0.041$), increasing the fraction of runs with $R^2\_{\mathrm{out}}>0.5$ from 14% to 34%. It is statistically indistinguishable from MDL and Ramlan et al.'s method, but combining DDEP with MDL ($\lambda=0.1$) strictly Pareto-dominates the better parent in 20/100 runs, supporting the complementarity of their extrinsic and intrinsic signals. In multidimensional evaluation, axis-aligned DDEP performs comparably to MDL and PySR, whereas its random-direction variant underperforms MDL ($p=0.012$). We therefore identify multidimensional generalisation as a current scope limitation.
