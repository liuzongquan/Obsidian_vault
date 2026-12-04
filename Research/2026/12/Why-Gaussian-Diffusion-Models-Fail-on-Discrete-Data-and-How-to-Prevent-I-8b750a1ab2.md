---
title: "Why Gaussian Diffusion Models Fail on Discrete Data and How to Prevent It?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.02028"
tags: ["扩散模型", "离散数据", "q-sampling"]
---

# Why Gaussian Diffusion Models Fail on Discrete Data and How to Prevent It?

分析高斯扩散在离散数据上失败的原因，指出临界区间多峰，提出自条件与q-sampling组合。

[阅读原文](https://arxiv.org/abs/2604.02028)

## 内容

arXiv:2604.02028v3 Announce Type: replace
Abstract: Diffusion models have become a standard approach for generative modeling in continuous domains, yet their application to discrete data remains challenging. We investigate why Gaussian diffusion models with the DDPM solver struggle to sample from discrete distributions that are represented as a mixture of delta-distributions in the continuous space. Using a toy Random Hierarchy Model, we identify a critical sampling interval in which the density of noisified data becomes multimodal. In this regime, DDPM occasionally enters low-density regions between modes producing out-of-distribution inputs for the model and degrading sample quality. We show that existing heuristics, including self-conditioning and a solver we term q-sampling, help alleviate this issue. Furthermore, we demonstrate that combining self-conditioning with switching from DDPM to q-sampling within the critical interval improves generation quality on real data. We validate these findings across conditional and unconditional tasks in multiple domains, including text, programming code, and proteins.
