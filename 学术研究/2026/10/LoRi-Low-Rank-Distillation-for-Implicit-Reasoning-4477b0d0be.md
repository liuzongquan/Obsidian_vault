---
title: "LoRi: Low-Rank Distillation for Implicit Reasoning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05315"
tags: ["LoRi", "隐式推理", "低秩蒸馏"]
---

# LoRi: Low-Rank Distillation for Implicit Reasoning

发现隐状态推理轨迹具低秩结构，提出LoRi低秩蒸馏框架，在LLaMA与Qwen的数学推理上接近显式CoT精度。

[阅读原文](https://arxiv.org/abs/2606.05315)

## 内容

arXiv:2606.05315v2 Announce Type: replace-cross
Abstract: Implicit chain-of-thought (iCoT) methods aim to internalize reasoning in large language models, but often underperform explicit CoT prompting. We empirically find that hidden-state reasoning trajectories exhibit low-rank structure. Motivated by this observation, we propose a low-rank distillation framework that transfers reasoning by aligning teacher and student trajectories in a shared low-rank tensor subspace using first- and second-order statistics. The resulting formulation captures the global structure of reasoning while supporting a compact latent reasoning process. We evaluate the method across multiple model families, including LLaMA and Qwen, at different scales on mathematical reasoning benchmarks. Our approach consistently improves performance, especially on challenging multi-step tasks, approaching explicit CoT accuracy and outperforming prior iCoT distillation methods.
