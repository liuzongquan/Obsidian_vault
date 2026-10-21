---
title: "Learned Readout Tokens for Extracting Large Language Model Confidence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27566"
tags: ["ScratchProbe", "置信度估计", "AUROC"]
---

# Learned Readout Tokens for Extracting Large Language Model Confidence

提出学习读出token的置信度探针ScratchProbe，在多个数据集与模型上优于现有token探针。

[阅读原文](https://arxiv.org/abs/2610.27566)

## 内容

arXiv:2610.27566v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly used within everyday applications where their responses have significant downstream impacts. For responsible deployment of such systems, we desire insight into how much we can trust their individual outputs. A popular approach for estimating LLM confidence is to train probes on the hidden states of the LLM's tokens to predict the correctness of the model's output. These probes typically read hidden states from tokens that are already in the model's vocabulary. In this work, we introduce a new approach to confidence probes that learn a new readout token and utilize its hidden states to train the probe. We show that our learned readout approach ScratchProbe outperforms its existing-token counterpart on a variety of datasets and LLMs. We also extend our method to a multi-token approach which we show provides further performance improvements. Finally, since the learned readout changes only the position a probe reads from, any existing probe can adopt it. Applied to a state-of-the-art probe, it improves AUROC on every backbone, in domain and out of domain.
