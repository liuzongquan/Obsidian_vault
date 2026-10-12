---
title: "CORE-Seg: Reasoning-Driven Segmentation for Complex Lesions via Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.05911"
tags: ["CORE-Seg", "病灶分割", "GRPO"]
---

# CORE-Seg: Reasoning-Driven Segmentation for Complex Lesions via Reinforcement Learning

发布ComLesion-14K推理分割基准并提出CORE-Seg框架，平均Dice达37.06%，失败率降至18.42%。

[阅读原文](https://arxiv.org/abs/2603.05911)

## 内容

arXiv:2603.05911v2 Announce Type: replace-cross
Abstract: Medical image segmentation is undergoing a paradigm shift from conventional visual pattern matching to cognitive reasoning analysis. Although Multimodal Large Language Models (MLLMs) have shown promise in integrating linguistic and visual knowledge, significant gaps remain: existing general MLLMs possess broad common sense but lack the specialized visual reasoning required for complex lesions, whereas traditional segmentation models excel at pixel-level segmentation but lack logical interpretability. In this paper, we introduce ComLesion-14K, the first diverse Chain-of-Thought (CoT) benchmark for reasoning-driven complex lesion segmentation. To accomplish this task, we propose CORE-Seg, an end-to-end framework integrating reasoning with segmentation through a Semantic-Guided Prompt Adapter. We design a progressive training strategy from SFT to GRPO, equipped with an adaptive dual-granularity reward mechanism to mitigate reward sparsity. Our Method achieves state-of-the-art results with a mean Dice of 37.06\% (14.89\% higher than the second-best baseline), while reducing the failure rate to 18.42\%. Project Page: https://xyxl024.github.io/CORE-Seg.github.io/
