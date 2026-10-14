---
title: "AlphaRLM: Aligning Language Models for Literature-Grounded Symbolic Factor Discovery"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14959"
tags: ["AlphaRLM", "因子挖掘", "强化学习"]
---

# AlphaRLM: Aligning Language Models for Literature-Grounded Symbolic Factor Discovery

论文提出AlphaRLM，用文献引导的算子装配与市场反馈奖励训练LLM构建可执行符号因子，在沪深300、中证1000与标普500上取得更优超额收益。

[阅读原文](https://arxiv.org/abs/2610.14959)

## 内容

arXiv:2610.14959v1 Announce Type: new
Abstract: Formulaic alpha mining seeks to discover executable expressions that capture predictive market signals in a vast, noisy search space. Recent LLM-based approaches use prompting, iterative search, or seed-factor evolution, leaving direct factor construction through policy learning less explored. To address this, we introduce AlphaRLM, a reinforcement-learning framework that trains LLMs to construct executable symbolic factors from financial literature without input factor expressions. AlphaRLM incorporates Literature-Guided Operator Assembly (LEGO), which conditions factor construction on literature-derived ideas and executable operators, providing semantic priors for exploration. It further aligns the generation policy with market feedback through executable-validity and grouped-return-separation rewards that capture non-monotonic structures across factor quantiles. Extensive experiments on CSI 300, CSI 1000, and S&P 500 show that AlphaRLM outperforms strong factor-mining and LLM-based baselines in annualized excess return. Notably, the 8B model achieves strong cross-market performance, highlighting the promise of literature-conditioned, market-aligned factor generation.
