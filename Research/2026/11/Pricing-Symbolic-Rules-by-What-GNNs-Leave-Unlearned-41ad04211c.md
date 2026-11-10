---
title: "Pricing Symbolic Rules by What GNNs Leave Unlearned"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12446"
tags: ["GNN", "符号规则", "互信息"]
---

# Pricing Symbolic Rules by What GNNs Leave Unlearned

用信息论精确刻画符号规则对GNN的增益，并在ZINC上自动发现环计数规则。

[阅读原文](https://arxiv.org/abs/2611.12446)

## 内容

arXiv:2611.12446v1 Announce Type: cross
Abstract: Symbolic knowledge (motif counts, ring counts, label constraints) is routinely added to graph neural networks (GNNs) and justified by their limited expressivity. We replace this yardstick with an exact one. The largest log-loss reduction a rule $S$ can give a model family is $I(Y;S\mid\sigma)$ given what the family computes; every realised gain splits exactly into this term plus repaid neural debt; and for a trained network with representation $T$ the value is $I(Y;S\mid T)$, the label information training failed to extract. Rule design thus becomes rule discovery: we score candidates on the network's out-of-fold residual against calibrated permutation nulls with family-wise error control. On ZINC, discovery recovers the hidden ring term $\max(0,\ell\_{\max}-6)$ of the target in three independent runs ($p\_{\mathrm{adj}}=0.001$) and beats expert cycle counts; frozen and applied to five unseen datasets it is never significantly worse than the plain network or the expert rule, and on BBBP it significantly beats both.
