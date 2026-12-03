---
title: "Neuron Populations Exhibit Divergent Selectivity with Scale"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.03990"
tags: ["Rosetta神经元", "神经元极化", "缩放律"]
---

# Neuron Populations Exhibit Divergent Selectivity with Scale

论文分析语言与视觉模型中Rosetta神经元占比随规模按次线性幂律下降，并发现神经元极化效应：随规模增大选择性增强、更趋单义。

[阅读原文](https://arxiv.org/abs/2606.03990)

## 内容

arXiv:2606.03990v2 Announce Type: replace-cross
Abstract: We investigate whether neuron populations within neural networks evolve predictably with scale, extending scaling laws beyond macroscopic observables such as loss. To probe this question, we study Rosetta Neurons, a previously characterized class of neurons whose activation patterns are similar across independently trained models (Dravid et al., 2023). In separate analyses of language models up to 30B parameters and vision models up to 5B parameters, we observe that the population of Rosetta Neurons follows a sublinear power law in model size, growing in absolute number but occupying a shrinking fraction of the total neuron count. We further observe a Neuron Polarization Effect: Rosetta Neurons become more selective with scale, consistent with increasing monosemanticity, separating from a growing non-Rosetta population that remains less selective. An analytical model balancing feature utility against limited neuron capacity explains the sublinear power-law scaling and this polarization effect. Finally, we find that Rosetta Neurons become more domain-specialized with scale and illustrate their selectivity through a targeted data-filtering case study for continued pretraining. Our results point to a scaling law for interpretable, shared neuron-level structure, linking model size to systematic changes in neuron universality, selectivity, and specialization.
