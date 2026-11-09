---
title: "Finding and using interpretable latents in a neutrino foundation model with sparse autoencoders"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.26090"
tags: ["中微子", "稀疏自编码器", "机制可解释性"]
---

# Finding and using interpretable latents in a neutrino foundation model with sparse autoencoders

将稀疏自编码器用于IceCube中微子基础模型，发现可验证物理概念图谱，并据此训练不确定性头。

[阅读原文](https://arxiv.org/abs/2608.26090)

## 内容

arXiv:2608.26090v2 Announce Type: replace-cross
Abstract: We present a first application of sparse-autoencoder-based mechanistic interpretability to particle physics. Studying a neutrino foundation model pretrained on IceCube data and fine-tuned for direction reconstruction, we identify a validated atlas of physical concepts in the model representation, using a strict validation protocol consisting of held-out tests, matched nuisance controls, and replication across independent dictionary trainings. Causal interventions show that the direction head barely draws on this atlas. Motivated by this underused information, we train an uncertainty head on the same event-level representation to predict the model's angular reconstruction error. Unlike the direction head, it depends causally on quality and brightness features from the atlas. These results suggest that mechanistic interpretability can reveal learned latent physics encoded within a model's internal representation and help design downstream tasks that exploit it.
