---
title: "A Theoretical Perspective on DDPM: The Denoising Process as an Exact Reverse-Time Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39256"
tags: ["DDPM", "扩散模型", "逆向过程"]
---

# A Theoretical Perspective on DDPM: The Denoising Process as an Exact Reverse-Time Diffusion

证明DDPM在真实初始数据下等于其离散前向过程的精确逆向，并给出涵盖DDPM与SMLD的离散时间统一框架。

[阅读原文](https://arxiv.org/abs/2611.39256)

## 内容

arXiv:2611.39256v1 Announce Type: cross
Abstract: Diffusion models have achieved remarkable success in generative models, yet the theoretical foundations of their discrete-time denoising processes remain less fully understood. The score-based SDE framework (Song and Ermon, 2019) unifies DDPM as a discretization of a continuous-time reverse-time SDE, and exactness in that framework is a property of the continuous-time limit rather than of the discrete sampler. In this paper we study a complementary notion: exactness with respect to the discrete forward process, i.e., whether the discrete-time forward diffusion process admits a bijective reverse built from an independent backward noise sequence (Dasgupta et al., 2026). We first show that the denoising process of DDPM, when the true initial data $x\_0$ is substituted, coincides with the exact discrete-time reverse of the DDPM forward diffusion process. We then develop a generalized framework for discrete-time forward diffusion processes and derive the corresponding exact reverse mapping and sampling-based reverse procedure. Furthermore, we show that the proposed framework encompasses the closed-form reverse processes of both DDPM and score-based models with Langevin dynamics (SMLD). These results provide a unified discrete-time perspective on exact reverse diffusion and offer a systematic theoretical foundation for constructing reverse processes in diffusion models.
