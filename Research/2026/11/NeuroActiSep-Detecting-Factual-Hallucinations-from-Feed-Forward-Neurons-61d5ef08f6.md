---
title: "NeuroActiSep: Detecting Factual Hallucinations from Feed-Forward Neurons in a Single Pass"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.14448"
tags: ["NeuroActiSep", "前馈神经元", "幻觉检测"]
---

# NeuroActiSep: Detecting Factual Hallucinations from Feed-Forward Neurons in a Single Pass

用最终提示token的前馈神经元排序训练幻觉分类器，稀疏神经元探针可媲美内部表示探针。

[阅读原文](https://arxiv.org/abs/2609.14448)

## 内容

arXiv:2609.14448v2 Announce Type: replace-cross
Abstract: Hallucination in large language models reduces their reliability and slows adoption. Various white-box studies have used internal representations to detect patterns of truthfulness and factuality. A less-studied approach is to identify feed-forward neurons correlated with hallucination. In this empirical study, we propose a method to rank feed-forward neurons at the final prompt token and use it to investigate the feasibility of utilizing them for hallucination detection in the first forward pass. Using a neuron selection dataset built from CounterFact for identifying neurons correlated with hallucination, we transfer the selected neuron identities to train hallucination classifiers on other factual question-answering datasets. Our work provides empirical evidence that probes trained using the features from sparse sets of selected neurons perform on par with probes trained on internal representations. We also analyze the distribution of selected neurons and the effects of layer depth and neuron budget on detection performance. Our results show that randomly drawn neuron sets are also competitive at larger budgets, suggesting that signals correlated with hallucination are distributed across many neurons, while selection can help in extremely sparse sets.
