---
title: "V-GIFT: Boosting Visual Instruction Tuning with Self-Supervised Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.12966"
tags: ["V-GIFT", "视觉指令微调", "自监督"]
---

# V-GIFT: Boosting Visual Instruction Tuning with Self-Supervised Guidance

提出V-GIFT，用自监督任务增强视觉指令微调，仅3-10%数据即提升MLLM视觉中心任务性能。

[阅读原文](https://arxiv.org/abs/2604.12966)

## 内容

arXiv:2604.12966v2 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) perform well on many vision-language tasks but often struggle with vision-centric problems that require fine-grained visual perception. Recent evidence suggests that this limitation arises not from weak visual representations, but from under-utilization of visual information during instruction tuning, where many tasks can be partially solved using language priors alone. We propose a simple and lightweight approach that augments visual instruction tuning with a small number of visually grounded self-supervised tasks expressed as natural language instructions. By reformulating classical self-supervised pretext tasks, such as rotation prediction, color matching, and cross-view correspondence, as image-instruction-response triplets, we introduce supervision that cannot be solved without relying on visual evidence. Our approach requires no human annotations, no architectural modifications, and no additional training stages. Across multiple models, training regimes, and benchmarks, injecting only a small fraction (3-10%) of such visually grounded instructions consistently improves performance on vision-centric evaluations. Our findings highlight instruction tuning with visually grounded SSL tasks as a powerful lever for improving visual perception in MLLMs through simple adjustments to the training data distribution. Code available at: https://github.com/sirkosophia/V-GIFT
