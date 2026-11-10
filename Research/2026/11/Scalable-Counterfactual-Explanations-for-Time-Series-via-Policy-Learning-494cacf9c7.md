---
title: "Scalable Counterfactual Explanations for Time Series via Policy Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11704"
tags: ["反事实解释", "时间序列", "策略学习"]
---

# Scalable Counterfactual Explanations for Time Series via Policy Learning

在自编码器隐空间训练actor-critic策略，一次前向即生成时间序列反事实，免去逐实例优化，13个UCR数据集验证。

[阅读原文](https://arxiv.org/abs/2611.11704)

## 内容

arXiv:2611.11704v1 Announce Type: cross
Abstract: Generating counterfactual (CF) explanations for time series is challenging due to complex temporal dependencies and the computational inefficiency of traditional instance-specific optimization. We propose a policy learning framework for counterfactual explanation in time series, trained as a one-step contextual-bandit policy-learning problem. By training an actor-critic agent in the latent space of a pre-trained autoencoder, our method learns a transferable policy that captures global structural regularities. Unlike existing methods that rely on iterative optimization for each new input, the learned policy enables direct generation of valid and plausible counterfactuals through a single forward pass, avoiding per-instance optimization at inference time. Experiments on 13 UCR benchmark datasets show that our framework achieves high validity and strong plausibility across multiple anomaly detection metrics. Overall, by decoupling counterfactual generation from per-instance optimization, the proposed method provides an efficient and scalable alternative to existing approaches for time series counterfactual explanations.
