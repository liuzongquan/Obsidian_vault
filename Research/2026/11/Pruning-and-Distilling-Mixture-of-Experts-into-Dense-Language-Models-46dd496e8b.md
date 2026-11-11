---
title: "Pruning and Distilling Mixture-of-Experts into Dense Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.28207"
tags: ["MoE转稠密", "知识蒸馏", "Qwen3-30B-A3B"]
---

# Pruning and Distilling Mixture-of-Experts into Dense Language Models

提出MoE专家剪枝分组拼接为稠密FFN再蒸馏，Qwen3-30B-A3B上平均准确率超稠密剪枝6.3个百分点。

[阅读原文](https://arxiv.org/abs/2605.28207)

## 内容

arXiv:2605.28207v3 Announce Type: replace-cross
Abstract: Mixture-of-Experts (MoE) is now the dominant architecture for frontier language models, yet it requires all expert parameters to be loaded in memory, making it less preferable for memory-constrained deployment. Existing compression methods reduce the number of experts but the output remains an MoE model with the same fundamental limitation. We present the first systematic framework for converting a trained MoE into a standard fully dense architecture: experts are scored, selected, and grouped, then concatenated into a dense FFN and refined by knowledge distillation from the MoE teacher. We evaluate 7 scoring, 5 grouping, and 2 magnitude scaling methods across a range of selected expert counts on Qwen3-30B-A3B, yielding 350 configurations. We find that the choice of scoring method is the most impactful, with our novel diversity-aware scoring consistently outperforming prior methods on Qwen3-30B-A3B, DeepSeek-V2-Lite, and GPT-OSS-20B. Under a controlled comparison at matched parameter count, MoE-to-dense outperforms dense-to-dense pruning by +6.3 pp in average downstream accuracy after ~4B-token distillation at 1.6x faster training wall-clock speed.
