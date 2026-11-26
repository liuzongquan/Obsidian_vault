---
title: "In- and Out-of-Distribution Generalization of Reasoning in Multimodal LLMs for Simple Visual Planning Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.15460"
tags: ["思维链", "视觉规划", "泛化"]
---

# In- and Out-of-Distribution Generalization of Reasoning in Multimodal LLMs for Simple Visual Planning Tasks

构建网格导航评估框架，系统考察多模态模型思维链在分布内外的泛化，发现坐标加文本描述的推理轨迹OOD表现最好。

[阅读原文](https://arxiv.org/abs/2602.15460)

## 内容

arXiv:2602.15460v2 Announce Type: replace-cross
Abstract: Integrating reasoning in (multimodal) large language models has recently led to significant improvement of their capabilities. However, generalization in reasoning models is still vaguely defined and poorly understood. In this work, we present an evaluation framework to rigorously examine how well chain-of-thought (CoT) approaches generalize in simple visual planning, specifically on a grid-based navigation task. The versatility of the task and its data allows us to fine-tune model variants using different input representations (visual and textual) and CoT reasoning strategies, and systematically evaluate them under both in-distribution (ID) and out-of-distribution (OOD) test conditions. Our experiments show that the out-of-distribution generalization (e.g., to larger maps) is largely impacted by the format used for input maps and CoT chains. Surprisingly, we find that coordinate-based reasoning traces which combine text descriptions yield the best OOD generalization. Moreover, CoT reproducing the steps of the A\* algorithm yields the state-of-the-art ID accuracy, and simple augmentation of the map solutions seen during training greatly boosts OOD results. Repeating the experiments with maps represented by coordinates yields similar results for another model family. Tests on structurally complex maps reveal a sharp performance drop when shortest solutions require many movement directions or turns. Additional fine-tuning on examples of directionally complex maps substantially recovers this performance. Finally, purely text-based models consistently outperform those utilizing image-based inputs, including a recently proposed approach relying on latent space reasoning.
