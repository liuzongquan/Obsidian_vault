---
title: "Task-Aware Reasoning for Unified Multi-Task Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36409"
tags: ["TAR", "视觉定位", "多任务推理"]
---

# Task-Aware Reasoning for Unified Multi-Task Visual Grounding

TAR用统一优势归一化和任务声明生成，联合强化学习多类视觉定位任务，在多个基准超越通用模型。

[阅读原文](https://arxiv.org/abs/2611.36409)

## 内容

arXiv:2611.36409v1 Announce Type: new
Abstract: Visual grounding spans a family of tasks, including spatial grounding, temporal grounding, spatio-temporal grounding, tracking, and segmentation. Recent work has shown that reinforcement learning can train these grounding tasks jointly within a single multimodal large language model. However, existing approaches normalize each task separately, placing related grounding tasks on different advantage scales. We propose Task-Aware Reasoning (TAR), which combines unified advantage normalization with a generated task declaration. We use a shared normalization denominator for all visual grounding tasks, placing their advantage magnitudes on a common reference scale. Since each grounding task requires its own reasoning process and output schema, the model first generates a task declaration that conditions all subsequent reasoning and output. Extensive experiments show that TAR achieves state-of-the-art performance among generalist models on most grounding benchmarks. Across representative benchmarks, TAR delivers gains of +4.4 AO on GOT-10k, +5.2 R@0.5 on ActivityNet, +3.3 cIoU on RefCOCOg, and +4.8 J&F on ReasonVOS over prior generalist models, while remaining competitive on general image and video QA.
