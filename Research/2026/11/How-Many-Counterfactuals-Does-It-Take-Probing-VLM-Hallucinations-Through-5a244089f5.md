---
title: "How Many Counterfactuals Does It Take? Probing VLM Hallucinations Through Circuits and Causal Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.08777"
tags: ["VLM幻觉", "反事实扰动", "电路发现"]
---

# How Many Counterfactuals Does It Take? Probing VLM Hallucinations Through Circuits and Causal Effects

研究VLM幻觉预测在反事实扰动下的样本复杂度，用因果影响指标与电路发现估计所需样本数。

[阅读原文](https://arxiv.org/abs/2606.08777)

## 内容

arXiv:2606.08777v2 Announce Type: replace-cross
Abstract: Visual Language Models (VLMs) are known to produce hallucinated predictions that are not grounded in visual evidence, yet existing approaches lack a principled understanding of how robust such predictions are under counterfactual perturbations. In this work, we study the sample complexity of counterfactual robustness for hallucinated outputs in VLMs. We define a causal influence metric based on log-probability differences between factual, counterfactual, and activation-patched runs, and use it to characterize the stability of hallucinated predictions. By leveraging circuit discovery techniques (CD-T), we identify model components responsible for these predictions and track their activation differences across counterfactual samples. We then derive empirical bounds on the minimum number of counterfactual samples m required to reliably detect instability in hallucinated outputs, using concentration inequalities and variance estimates of the causal influence distribution.
