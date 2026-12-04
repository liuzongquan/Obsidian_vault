---
title: "MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05121"
tags: ["MMSearchArt", "多模态检索", "深度研究"]
---

# MMSearchArt: Training Unified Multimodal Deep Research Agents with Scalable Synthetic Task Mixtures

MMSearchArt用视觉在环数据合成与混合任务后训练，在多模态问答与开放研究基准上达SOTA。

[阅读原文](https://arxiv.org/abs/2612.05121)

## 内容

arXiv:2612.05121v1 Announce Type: new
Abstract: Multimodal deep research agents extend internal knowledge with diverse external information sources. Their effectiveness depends on three core capabilities: visual grounding, cross-modal evidence seeking, and evidence organization and presentation. These capabilities underpin a broad spectrum of tasks, from targeted visual question answering to open-ended research. However, existing systems predominantly focus on task-specific optimization and predefined workflows, limiting their adaptability across tasks and environments. We present MMSearchArt, a unified multimodal deep research agent that develops these generalizable research capabilities to address heterogeneous information needs and satisfy task-specific requirements. To this end, we develop a vision-in-the-loop data synthesis framework that generates both visually objective answering and open-ended research tasks spanning diverse cross-modal reasoning patterns. We synthesize long-horizon tasks through dependency-aware compositional visual reasoning and employ environment-first synthesis to generate research tasks and rubrics from topic-specific workspaces. We further develop an effective post-training recipe integrating trajectory synthesis and quality assessment, mixed-task supervised fine-tuning, and mixed-task reinforcement learning across multiple harnesses. The reinforcement learning stages incorporate both rubrics based pointwise and pairwise reward signals to provide complementary feedback for policy optimization. Extensive evaluation on multimodal question-answering and open-ended research benchmarks demonstrates that MMSearchArt achieves state-of-the-art performance among frontier post-trained models and outperforms closed-source baselines.
