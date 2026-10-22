---
title: "Rethinking Agentic Model Orchestration for Time Series Forecasting"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29504"
tags: ["FairAMO", "时间序列预测", "模型编排"]
---

# Rethinking Agentic Model Orchestration for Time Series Forecasting

提出FairAMO受控评测协议，发现智能体模型编排带来的增益受候选模型互补性限制，最优编排相对最佳单模型MASE降幅不足6%。

[阅读原文](https://arxiv.org/abs/2610.29504)

## 内容

arXiv:2610.29504v1 Announce Type: cross
Abstract: Time series foundation models (TSFMs) perform unevenly across forecasting tasks. Recent work uses agentic model orchestration (AMO) to select or combine TSFMs, often outperforming individual forecasters. Yet these gains may reflect stronger or more complementary candidates rather than better orchestration. To disentangle these effects, we introduce FairAMO, a controlled evaluation protocol with frozen candidate forecasts. Experiments on GIFT-Eval show that AMO improves accuracy, but its gains are bounded by the candidate TSFMs. The best orchestrators reduce MASE by less than 6% relative to the best single TSFM across all tasks. These gains depend on complementarity (different candidates excel on different tasks) rather than the number of candidates. Adding members yields diminishing returns, and a redundant member can erase these gains. The value of historical evidence also saturates quickly. A few recent windows capture all gains, and further history adds none. These findings separate system-level forecasting gains from the contribution of orchestration itself.
