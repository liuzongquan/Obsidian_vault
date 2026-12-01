---
title: "Minimizing Targeted Activations: What Changes When a Prompt Suppresses an Evaluation Readout?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.25907"
tags: ["激活抑制", "评估识别", "Llama-3.2-3B"]
---

# Minimizing Targeted Activations: What Changes When a Prompt Suppresses an Evaluation Readout?

在Llama-3.2-3B上优化前缀以压低评估相关内部投影，但模型判定文本为测试的平均对数几率反从1.40升至1.81。

[阅读原文](https://arxiv.org/abs/2607.25907)

## 内容

arXiv:2607.25907v2 Announce Type: replace-cross
Abstract: If a prompt lowers an internal score associated with test-taking, does a language model also judge the same passage less likely to be a test? We study this question by holding six evaluation passages fixed and optimizing a prefix separately for each on Llama-3.2-3B-Instruct. Search uses gradients and activations offline. The resulting text can then be submitted through an ordinary text interface. Across two search seeds and two fluency weights, every optimized prefix lowered the targeted projection relative to the passage alone. Yet the model's average log-odds of answering yes to evaluation questions rose from 1.40 to 1.81. The six passage-level changes ranged from +0.17 to +1.02. In a follow-up on the same passages, direct intervention on either of two directions, a two-dimensional subspace, or one neuron changed self-classification by at most 0.012 log-odds at the tested position and dose. In a separate search that could replace the whole input, one sparse feature in Llama-3.1-8B-Instruct reached zero at all four fluency weights. The model's answers varied in both directions. On transfer to a smaller Llama model, strings optimized against a random direction also lowered self-classification. These results establish that selected coordinates can be suppressed by changing the input. What the model does on an evaluation remains a separate empirical question.
