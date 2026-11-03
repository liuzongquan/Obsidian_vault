---
title: "Offline Materials Optimization with CliqueFlowmer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06082"
tags: ["CliqueFlowmer", "材料发现", "离线优化"]
---

# Offline Materials Optimization with CliqueFlowmer

提出将派系式离线模型优化融入Transformer与流生成的CliqueFlowmer，生成材料在目标属性上显著优于生成式基线，并开源代码与权重。

[阅读原文](https://arxiv.org/abs/2603.06082)

## 内容

arXiv:2603.06082v5 Announce Type: replace
Abstract: Recent advances in deep learning inspired neural network-based approaches to computational materials discovery (CMD). A plethora of problems in this field involve finding materials that optimize a target property. Nevertheless, the increasingly popular generative modeling methods are ineffective at boldly exploring attractive regions of the materials space due to their maximum likelihood training. In this work, we offer an alternative CMD technique based on offline model-based optimization (MBO) that fuses direct optimization of a target material property into generation. To that end, we introduce a domain-specific model, dubbed CliqueFlowmer, that incorporates recent advances of clique-based MBO into transformer and flow generation. We validate this model's optimization abilities and show that materials it produces strongly outperform those from generative baselines. To support specialized materials discovery applications and broader interdisciplinary research, we release our code (https://github.com/znowu/CliqueFlowmer), model weights (https://huggingface.co/iamkuba/CliqueFlowmer), and an interactive demo (https://cliqueflowmer.znowu.workers.dev).
