---
title: "Continual Concept Personalization in Diffusion Models via Residual-Space Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28567"
tags: ["持续个性化", "扩散模型", "残差适配"]
---

# Continual Concept Personalization in Diffusion Models via Residual-Space Adaptation

将残差空间适配扩展到扩散模型持续概念个性化，实现高保真且近零遗忘。

[阅读原文](https://arxiv.org/abs/2610.28567)

## 内容

arXiv:2610.28567v1 Announce Type: new
Abstract: Text-to-image personalization aims to equip pretrained diffusion models with the ability to learn user-specific concepts from only a few reference images. Existing methods, however, typically train each concept independently or assume that all concepts are available simultaneously. In practical applications, concepts often arrive sequentially, requiring models to continually learn new subjects, objects, or styles while minimizing interference with previously acquired concepts. We address this continual concept personalization setting by extending residual-space adaptation to the stochastic adaptation process of pretrained diffusion models. Our work achieves the highest concept fidelity among competing continual personalization methods while maintaining near-zero forgetting. Beyond these empirical gains, the learned residual-space dynamics reveal where adaptation capacity is concentrated within the diffusion model. Restricting adaptation to the identified layers by our method preserves nearly the same performance while reducing the number of trainable parameters by up to 72\%, demonstrating that residual-space dynamics can identify the layers that contribute most to continual concept personalization and directly guide more parameter-efficient adaptation.
