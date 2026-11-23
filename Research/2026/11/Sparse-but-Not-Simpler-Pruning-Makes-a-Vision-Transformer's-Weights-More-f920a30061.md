---
title: "Sparse but Not Simpler: Pruning Makes a Vision Transformer's Weights More Modular, but Not Its Computation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.15919"
tags: ["IMPACT", "剪枝", "ViT可解释性"]
---

# Sparse but Not Simpler: Pruning Makes a Vision Transformer's Weights More Modular, but Not Its Computation

用IMPACT框架比较稠密与剪枝ViT，发现剪枝只让权重更模块化、节点级电路并未简化，解释性比较需稠密微调对照。

[阅读原文](https://arxiv.org/abs/2603.15919)

## 内容

arXiv:2603.15919v3 Announce Type: replace
Abstract: Sparse networks are often expected to be easier to interpret, and language models trained with sparse weights have much smaller circuits than dense ones. We test whether pruning brings this benefit to vision transformers with IMPACT, an evaluation that compares dense and pruned models on weights, neurons, sparse-autoencoder features, class circuits and attribution maps, with a dense model finetuned without pruning as a control. Pruning makes the weights more modular, but no other level becomes simpler than the dense model. Decisions are compared through class circuits, the small sets of nodes behind the decision for one class, extracted so that circuits of different models are comparable. Restoring the weights that pruning removed from a class's dense circuit undoes most of that class's damage, far more than restoring as many weights elsewhere, so the circuits hold what each class depends on. Pruned circuits hold far fewer weights, but only because pruning removed weights everywhere; counted in nodes, they are no smaller and no less shared. Sparser or more modular weights are therefore no evidence of simpler decisions. At the other levels, finetuning alone changes the measures about as much as pruning does, so comparing the interpretability of compressed models needs a finetuned dense control.
