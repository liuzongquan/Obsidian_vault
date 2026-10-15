---
title: "AlphaRLM: Aligning Language Models for Literature-Grounded Symbolic Factor Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14959"
tags: ["AlphaRLM", "因子挖掘", "强化学习"]
---

# AlphaRLM: Aligning Language Models for Literature-Grounded Symbolic Factor Discovery

提出AlphaRLM强化学习框架，从金融文献出发构建可执行符号因子并提升超额收益。

[阅读原文](https://arxiv.org/abs/2610.14959)

## 内容

arXiv:2610.14959v2 Announce Type: new
Abstract: Formulaic alpha mining seeks to discover executable expressions that capture predictive market signals in a vast, noisy search space. Recent LLM-based approaches use prompting, iterative search, or seed-factor evolution, leaving direct factor construction through policy learning less explored. To address this, we introduce AlphaRLM, a reinforcement-learning framework that trains LLMs to construct executable symbolic factors from financial literature without input factor expressions. AlphaRLM incorporates Literature-Guided Operator Assembly (LEGO), which conditions factor construction on literature-derived ideas and executable operators, providing semantic priors for exploration. It further aligns the generation policy with market feedback through executable-validity and grouped-return-separation rewards that capture non-monotonic structures across factor quantiles. Extensive experiments on CSI 300, CSI 1000, and S&P 500 show that AlphaRLM outperforms strong factor-mining and LLM-based baselines in annualized excess return. Notably, the 8B model achieves strong cross-market performance, highlighting the promise of literature-conditioned, market-aligned factor generation.
