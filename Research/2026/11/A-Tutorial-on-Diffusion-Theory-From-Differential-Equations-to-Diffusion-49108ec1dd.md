---
title: "A Tutorial on Diffusion Theory: From Differential Equations to Diffusion Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.22586"
tags: ["扩散模型", "SDE", "教程"]
---

# A Tutorial on Diffusion Theory: From Differential Equations to Diffusion Models

统一教程从SDE推导扩散模型训练目标，连接DDPM与VP-SDE及两类引导生成。

[阅读原文](https://arxiv.org/abs/2605.22586)

## 内容

arXiv:2605.22586v4 Announce Type: replace-cross
Abstract: Diffusion models have emerged as a leading framework for generative modeling, yet their mathematical foundations are often presented in separate treatments. This tutorial offers a unified, self-contained introduction organized into three parts. First, we construct a forward generative stochastic differential equation (SDE) that transports noise to data, marginalize over the clean data endpoint, and derive training objectives directly from the forward dynamics. Second, we begin with a conditional path from data to noise, marginalize it to obtain the forward process, and derive the corresponding reverse-time SDE and training objectives. Within this forward-reverse framework, we also establish the connection between denoising diffusion probabilistic models (DDPMs) and variance-preserving (VP) SDEs. Third, we review numerical methods for solving SDEs and discuss two approaches to guided generation: classifier guidance and classifier-free guidance.
