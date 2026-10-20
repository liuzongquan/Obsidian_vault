---
title: "Comparing Sparsified MLPs and Transcoders: Many Transcoder Features Are Neurons in Disguise"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24521"
tags: ["Transcoder", "MLP神经元", "可解释性"]
---

# Comparing Sparsified MLPs and Transcoders: Many Transcoder Features Are Neurons in Disguise

比较稀疏MLP与Transcoder特征，发现许多Transcoder特征实为伪装神经元，挑战其必要性。

[阅读原文](https://arxiv.org/abs/2610.24521)

## 内容

arXiv:2610.24521v1 Announce Type: new
Abstract: MLP neurons in transformer language models are widely understood to be polysemantic, motivating transcoders - sparse, learned approximations of MLP layers - as interpretable replacement models for mechanistic analysis. However, recent work shows that MLP neurons can be used to recover sparse, interpretable circuits (Arora et al. 2026, Ye et al. 2025), raising the question of whether transcoders are necessary for circuit analysis.
We define neuron features as transcoder features whose weights are strongly aligned with individual MLP neurons, and show that they account for a substantial fraction of active features in late layers across 13 open-source transcoders. Only neuron features have a stable correspondence with something in the underlying MLP: other features vary more between training runs, do not match the MLP's Jacobian, and change less significantly from their random initialization. Our findings reframe MLP neurons as a stronger basis for interpretability than commonly assumed, and call for better methods of attributing the non-neuron structure that is used by the model.
