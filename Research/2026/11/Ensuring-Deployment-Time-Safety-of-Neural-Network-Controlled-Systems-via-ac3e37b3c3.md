---
title: "Ensuring Deployment-Time Safety of Neural Network Controlled Systems via Localized Certificate Repair"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33813"
tags: ["障碍证书", "局部修复", "部署时安全"]
---

# Ensuring Deployment-Time Safety of Neural Network Controlled Systems via Localized Certificate Repair

论文提出自适应分段障碍证书，在部署时局部修复新出现不安全区域，平均数十秒完成且比重训快17.3倍。

[阅读原文](https://arxiv.org/abs/2611.33813)

## 内容

arXiv:2611.33813v1 Announce Type: new
Abstract: Barrier certificates provide formal safety guarantees for neural network controlled systems by ensuring that system trajectories avoid unsafe regions over time. However, after deployment, previously unseen obstacles or constraint changes may introduce new unsafe regions, invalidating the original certificate and potentially leading to unsafe behavior. We address this setting with adaptive piecewise barrier certificates, which preserve the original certificate and policy in unchanged regions while introducing localized updates around newly emerged unsafe regions. The central question is how to perform such updates efficiently during system execution without retraining from scratch. Our key idea is to cast deployment-time adaptation as a localized certificate repair problem and reduce it to an optimization task that leverages the learned structure of previous barrier certificates, enabling fast updates without global retraining. We further design a staged repair framework that progressively transitions from localized repair to joint policy-certificate updates and, when necessary, localized retraining. Empirical results on four benchmarks with five new obstacles show that our method succeeds in all cases and completes within tens of seconds on average, whereas retraining from scratch fails in most cases. On instances where retraining succeeds, our method is 17.3$\times$ faster on average. It incurs only 16.2% performance degradation relative to the original policy.
