---
title: "Market-Conditioned JEPA: Learning from Unpredictable Market Shocks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13572"
tags: ["MC-JEPA", "金融市场", "自监督"]
---

# Market-Conditioned JEPA: Learning from Unpredictable Market Shocks

提出市场条件JEPA，用留一市场因子条件预测A股，在流动性与风险目标上优于单资产方法。

[阅读原文](https://arxiv.org/abs/2611.13572)

## 内容

arXiv:2611.13572v1 Announce Type: cross
Abstract: Much of the variation in financial time series is driven by market-wide shocks that cannot be predicted from an asset's own history. Per-asset self-supervised learning treats this variation as irreducible noise. Under a latent factor model, we show that conditioning prediction on the realized market factor makes the asset's market exposure necessary for optimal prediction, while reducing the noise against which the asset-specific component is learned. Building on this insight, we introduce Market-Conditioned JEPA (MC-JEPA), a joint-embedding predictive architecture for financial time series. During training, we construct a leave-one-out market condition for each asset from the future target embeddings of other assets and incorporate it through factor loadings derived from the asset's own representation. On 11 years of minute-level Chinese A-share data, MC-JEPA improves over per-asset JEPA across nine targets spanning returns, market exposure, risk, and liquidity, with the strongest and most statistically significant gains in exposure, risk, and liquidity. It achieves the best RankIC on all liquidity targets and on return horizons from two hours to five days, outperforming time-series foundation models and self-supervised baselines, and delivers the best portfolio performance in a historical backtest. Ablations show that the return and exposure gains require the condition to be aligned with the realized market movement. After restoring the volatility scale removed by normalization, the predictor's factor loadings rank stocks by market beta nearly as well as a supervised probe, without labels. A synthetic factor-model study with known parameters shows that conditioning improves the recovery of both market exposure and the asset-specific component.
