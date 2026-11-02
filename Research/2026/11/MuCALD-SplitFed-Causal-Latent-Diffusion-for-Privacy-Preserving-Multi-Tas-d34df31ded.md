---
title: "MuCALD-SplitFed: Causal-Latent Diffusion for Privacy-Preserving Multi-Task Split-Federated Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.04108"
tags: ["MuCALD", "拆分联邦", "医学分割"]
---

# MuCALD-SplitFed: Causal-Latent Diffusion for Privacy-Preserving Multi-Task Split-Federated Medical Image Segmentation

提出结合因果表示与潜扩散的多任务拆分联邦框架，改善医学分割并降低分割点信息泄漏。

[阅读原文](https://arxiv.org/abs/2605.04108)

## 内容

arXiv:2605.04108v2 Announce Type: replace
Abstract: Federated Learning enables decentralized training by aggregating model updates across clients without sharing raw data, while Split Federated Learning further partitions the model between clients and a server to reduce computation and communication at the client side. However, decentralized medical institutions rarely operate on a single shared task, making standard Federated and SplitFed collaborations poorly aligned with real clinical workflows. Multi-task FL extends these frameworks by allowing clients to handle different tasks, but often introduces instability and privacy vulnerabilities. This study proposes \textbf{MuCALD-SplitFed}, a multi-task SplitFed framework that integrates causal representation learning and latent diffusion. Experiments show MuCALD-SplitFed consistently improves segmentation, while baseline SplitFed fails to converge. The proposed approach further reduces information leakage at split points, mitigating reconstruction-based and membership inference attacks. Additionally, MuCALD SplitFed outperforms state-of-the-art personalized FL and multi-task FL approaches. The code repository is: https://github.com/ChamaniS/MuCALD\_SplitFed.
