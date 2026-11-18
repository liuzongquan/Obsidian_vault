---
title: "ThermLeT: Transformer-based Temperature Prediction for 2.5D Chiplet Architecture"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21954"
tags: ["ThermLeT", "2.5D芯粒", "热仿真"]
---

# ThermLeT: Transformer-based Temperature Prediction for 2.5D Chiplet Architecture

提出多模态Transformer代理模型ThermLeT预测2.5D芯粒稳态温度，13毫秒完成推理，RMSE 3.16℃并较ThermEDGe提升35%精度。

[阅读原文](https://arxiv.org/abs/2611.21954)

## 内容

arXiv:2611.21954v1 Announce Type: cross
Abstract: The drive toward heterogeneous 2.5D chiplet packages promises unmatched performance and customization, yet the resulting density amplifies thermal challenges. To facilitate rapid design space exploration, we present ThermLeT, a multimodal transformer-based, scale invariant surrogate that integrates power density maps, spatial coordinate embeddings, material properties and heat transfer rate to predict steady state temperature in 13 ms, about four orders of magnitude faster than conventional finite element solvers such as ANSYS. To train the transformer model, we also create a dataset of 6,221 chiplet layouts perturbed from three representative architectures. On a 150 sample test set, ThermLeT achieves an RMSE of 3.16{\deg}C and an MAE of 2.24{\deg}C, improving accuracy by 35% over ThermEDGe and by 71% over HotSpot, while running approximately 6x and 11x lower inference latencies respectively. Ablation studies confirm robust generalization to unseen floorplans. Code and dataset available at https://github.com/MicroSystemsDesignLab/ThermLeT
