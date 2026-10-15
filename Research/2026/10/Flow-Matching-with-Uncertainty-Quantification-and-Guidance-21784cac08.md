---
title: "Flow Matching with Uncertainty Quantification and Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.10326"
tags: ["UA-Flow", "流匹配", "不确定性量化"]
---

# Flow Matching with Uncertainty Quantification and Guidance

论文提出UA-Flow，在流匹配中联合预测速度场与异方差不确定性，并用不确定性引导改善ImageNet和CIFAR-10生成质量。

[阅读原文](https://arxiv.org/abs/2602.10326)

## 内容

arXiv:2602.10326v3 Announce Type: replace
Abstract: Despite the remarkable success of sampling-based generative models such as flow matching, they can still produce samples of inconsistent or degraded quality. To assess sample reliability and improve sample fidelity, we propose uncertainty-aware flow matching (UA-Flow), a lightweight extension of flow matching that predicts the velocity field together with heteroscedastic uncertainty. UA-Flow estimates spatially localized sample uncertainty by propagating velocity uncertainty through the flow dynamics. The resulting estimates serve as reliability signals that reflect data-manifold support for each generated sample or region. We further use them to steer generation via uncertainty-aware guidance (UG) and uncertainty-aware classifier-free guidance (UCFG). Experiments on ImageNet and CIFAR-10 show that UA-Flow's uncertainty tracks sample fidelity more consistently than element-wise baselines and that these signals also carry information about data-manifold support. On ImageNet, UG increases precision at the cost of recall and improves FID, while UCFG maintains lower FID than CFG at large guidance scales.
