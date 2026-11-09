---
title: "JEPAhead: From Inpainting to Causal Forecasting for Urban Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08657"
tags: ["JEPAhead", "V-JEPA", "驾驶预测"]
---

# JEPAhead: From Inpainting to Causal Forecasting for Urban Driving

将预训练V-JEPA1预测器微调为因果预测，CARLA Town12上591候选中检索正确未来达69.0%，持久性基线55.3%。

[阅读原文](https://arxiv.org/abs/2611.08657)

## 内容

arXiv:2611.08657v1 Announce Type: cross
Abstract: We fine-tune a pre-trained V-JEPA1 predictor from bidirectional latent inpainting to action-free causal forecasting while keeping the encoder frozen. Using contiguous past observations, horizon-aligned targets, and group-level causal attention, the model forecasts eight future token groups, corresponding to sixteen frames, in one forward pass. On CARLA Town12, it retrieves the correct future among 591 candidates in 69.0% of cases, compared with 55.3% for persistence, with greater gains at longer horizons and on tokens exhibiting greater change. It also outperforms a compact predictor trained from scratch with six times fewer parameters. Semantic analysis indicates driving-relevant information in predicted features: a fixed linear probe trained on real encoder tokens achieves 0.16 mIoU on patches undergoing semantic-class changes, versus 0.13 for persistence. Vehicle-conditioned retrieval improves over persistence by 15 percentage points at the longest horizon. Pixel-space evaluation shows modest L1 gains but little improvement under LPIPS, motivating direct evaluation through latent and semantic measures alongside an oracle reconstruction reference. These findings support further investigation of latent forecasting for driving perception, while downstream utility remains unverified.
