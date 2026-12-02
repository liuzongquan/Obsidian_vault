---
title: "Design Space for Scaling Continuous Memory in Multimodal Computer-Use Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.09038"
tags: ["连续记忆", "Computer-Use Agent", "Qwen-VL"]
---

# Design Space for Scaling Continuous Memory in Multimodal Computer-Use Agents

研究多模态电脑操作Agent连续记忆设计空间，仅微调1.2%参数即提升长程与分布偏移成功率。

[阅读原文](https://arxiv.org/abs/2510.09038)

## 内容

arXiv:2510.09038v2 Announce Type: replace
Abstract: To better generalize across unfamiliar scenarios and tasks, equipping Computer-Use Agents with external memory has emerged as an important topic. Existing methods convert past trajectories into lengthy text sequences to compose the memory bank, which increases the context length required for memory augmentation and can omit key visual cues (e.g. widget size and position). To reduce the cost while preserving visual information, we leverage the continuous memory that encodes each trajectory into fixed-length continuous embeddings using the VLM itself as an encoder. We systematically study the design space of continuous memory along four dimensions: the number of in-context samples, memory bank size, backbone model size, and the number of continuous embeddings. Within the evaluated ranges, we observe positive empirical scaling trends as we increase the number of in-context samples, the memory bank size, and the backbone model size. To take advantage of these trends, we create a low-cost data synthesis pipeline to collect 188,451 trajectories. By fine-tuning only 1.2% of parameters in the memory encoder with 1,500 samples, our memory-augmented agent consistently improves success rates under long horizons and distribution shifts. Notably, the Qwen-VL series of models, ranging from 2B to 32B, equipped with continuous memory achieve comparable performance to state-of-the-art closed-source models (e.g. GPT-4o, Gemini-2.5-Pro).
