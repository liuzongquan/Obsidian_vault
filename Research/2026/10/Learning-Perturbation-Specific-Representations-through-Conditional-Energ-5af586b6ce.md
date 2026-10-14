---
title: "Learning Perturbation-Specific Representations through Conditional Energy Prior for Cellular Response Prediction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18456"
tags: ["PerturbEnergy", "条件能量先验", "细胞响应预测"]
---

# Learning Perturbation-Specific Representations through Conditional Energy Prior for Cellular Response Prediction

提出PerturbEnergy，在扰动表示上引入条件能量先验并证明其ELBO等价且提升互信息下界，潜空间扰动识别提升最多83.2%。

[阅读原文](https://arxiv.org/abs/2610.18456)

## 内容

arXiv:2610.18456v1 Announce Type: cross
Abstract: AI-based cellular perturbation prediction is essential to accelerate drug discovery and therapeutic identification. However, perturbation-specific signals are generally obscured by cellular complexity, making it difficult for existing methods to correctly capture perturbation effects. To address this problem, we propose PerturbEnergy, which introduces a conditional energy-based prior over perturbation representations. It assigns lower energy (higher probability) to representations compatible with the given perturbation and higher energy to others, thereby explicitly tilting the latent space toward perturbation-preferred regions. Besides, PerturbEnergy can be integrated into autoencoder architectures as we find its Evidence Lower Bound (ELBO) is equivalent to the ELBO of the complete autoencoder. We further prove that optimizing PerturbEnergy increases the lower bound on the conditional mutual information between representation and perturbation. Extensive experiments on four benchmark datasets demonstrate the effectiveness of our PerturbEnergy: it improves perturbation recognition especially in latent space with improvement of up to 83.2\%; It also achieves state-of-the-art performance for predicting top-50/100/200 differentially expressed gene(DEG) response and remaining competitive on highly variable gene(HVG) prediction. The code is provided: https://github.com/BlueWhaleLab/PerturbEnergy
