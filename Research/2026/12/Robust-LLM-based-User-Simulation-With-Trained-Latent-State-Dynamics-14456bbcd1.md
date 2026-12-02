---
title: "Robust LLM-based User Simulation With Trained Latent-State Dynamics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02238"
tags: ["用户模拟器", "隐状态", "EM算法"]
---

# Robust LLM-based User Simulation With Trained Latent-State Dynamics

提出RUSTLeD概率框架学习用户模拟器隐状态动态，提升对未见Agent的离策略泛化。

[阅读原文](https://arxiv.org/abs/2612.02238)

## 内容

arXiv:2612.02238v1 Announce Type: cross
Abstract: User simulators for training and evaluating LLM-based conversational agents must perform well off-policy (i.e., when facing novel agents). Recent work has argued that explicitly modeling user latent state can improve simulator fidelity and off-policy robustness, but treating that state as a latent variable in LLM-based user simulation faces challenges such as intractability and unidentifiability given observational data. Consequently, latent-state simulation has generally been approached heuristically. We develop RUSTLeD, a principled probabilistic framework for latent-state learning that formalizes fine-tuning on latent-state labels as posterior-regularized maximization of the marginal likelihood of observed conversational data, smoothly interpolating between teacher distillation and autoencoding. Our self-normalized importance sampling EM algorithm (SNIS-EM) addresses the problems facing current heuristic approaches. Beyond offering sound probabilistic foundations for latent-state simulation, RUSTLeD yields simulators that generalize better to unseen agents than natural baselines, both in the likelihood of held-out human conversations and in reproducing human behavior.
