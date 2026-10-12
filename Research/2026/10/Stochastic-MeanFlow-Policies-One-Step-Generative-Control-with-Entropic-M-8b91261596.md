---
title: "Stochastic MeanFlow Policies: One-Step Generative Control with Entropic Mirror Descent"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.21282"
tags: ["SMFP", "一步生成", "镜像下降"]
---

# Stochastic MeanFlow Policies: One-Step Generative Control with Entropic Mirror Descent

提出随机MeanFlow策略SMFP，用一步生成策略结合熵正则镜像下降，在MuJoCo多模态动作控制中表现优异。

[阅读原文](https://arxiv.org/abs/2605.21282)

## 内容

arXiv:2605.21282v3 Announce Type: replace-cross
Abstract: Combining entropy regularisation with mirror descent in online off-policy reinforcement learning requires expressive policies with efficient sampling and explicit entropy control. Gaussian policies struggle to represent multimodal targets, whereas generative policies often require iterative sampling or lack tractable entropy estimates. We introduce Stochastic MeanFlow Policies (SMFP), a one-step generative policy class that combines MeanFlow-based noise-to-action mappings with Gaussian reparameterisation. The latent mapping captures diverse action modes, while a learnable conditional Gaussian scale provides an analytic entropy lower bound. We use this bound to regulate stochasticity alongside direct value guidance and advantage-weighted MeanFlow regression, enabling entropy-regularised mirror-descent learning with one-step policies. Across seven MuJoCo benchmarks, SMFP achieves strong performance against Gaussian and generative baselines with single-step inference. Additional experiments demonstrate multimodal action modelling and effective exploration in sparse-reward navigation.
