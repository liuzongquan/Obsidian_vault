---
title: "Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02142"
tags: ["Late Activation", "扩散RL", "多样性"]
---

# Late Activation: A Better Reward-Diversity Trade-off for RL-Tuned Flow Models

发现RL微调扩散模型的多样性崩塌发生在高噪声前几步，改为低噪声后再启用适配器，保留96%奖励增益且多样性高25%。

[阅读原文](https://arxiv.org/abs/2612.02142)

## 内容

arXiv:2612.02142v1 Announce Type: cross
Abstract: Online reinforcement learning (RL) has become a standard way to align text-to-image flow models with human preferences, but it erodes a property users value as much as quality: variety. After RL tuning, the images for one prompt converge on one composition; on SD3.5-Medium tuned with DiffusionNFT, held-out CLIP diversity falls to 38% of the base model's. Rather than retrain with a new objective, as most existing remedies do, we ask where along the sampling path diversity is lost and whether the reward needs that loss. Switching the adapter off by noise level reveals a sharp asymmetry: the collapse happens in the first few high-noise steps, where the adapter steers every seed toward the same layout, while the reward added there is largely redundant, since later steps recover it from the base model's own composition. Training needs these steps; sampling does not. We therefore propose late activation: the base model composes the image and hands over to the adapter below a noise level {\tau}, with no retraining and no extra network evaluations. It keeps 96% of NFT's reward gain with 25% higher CLIP diversity and 23% less drift, beats early stopping and velocity or LoRA-weight scaling at matched reward, matches annealed guidance at half its sampling time, and holds across three rewards and four RL methods. Paired with a stronger training tilt, it improves on default NFT in reward and diversity at once, over ten training seeds per arm. Our noise-level attribution also offers a simple diagnostic of where RL tuning gains reward and loses diversity.
