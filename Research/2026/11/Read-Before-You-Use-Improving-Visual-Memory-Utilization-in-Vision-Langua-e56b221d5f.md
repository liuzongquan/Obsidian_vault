---
title: "Read Before You Use: Improving Visual Memory Utilization in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33687"
tags: ["MemRU", "视觉记忆", "VLM"]
---

# Read Before You Use: Improving Visual Memory Utilization in Vision-Language Models

提出MemRU两阶段训练提升VLM读取和使用多模态记忆，8B模型在三个未见记忆系统上优于Qwen3-VL-32B。

[阅读原文](https://arxiv.org/abs/2611.33687)

## 内容

arXiv:2611.33687v1 Announce Type: cross
Abstract: Multimodal memory enables long-horizon vision-language agents to preserve and retrieve past experiences. While prior research has focused on memory construction and retrieval, effectively using the provided memory remains a challenge for vision-language models (VLMs). We find that VLMs often fail to answer downstream questions even when sufficient multimodal evidence is provided. To investigate why VLMs struggle, we replace memory images with reference captions and observe substantial performance gains, suggesting difficulties in reading visual evidence directly. However, model-generated captions may omit critical information, limiting this approach in practice. These limitations motivate a closer examination of memory utilization, revealing failures in both evidence reading and downstream question answering. Building on this distinction, we propose \textbf{MemRU}, a two-stage training framework that improves evidence reading through supervised fine-tuning (Read SFT) and downstream evidence utilization through Group Relative Policy Optimization (Use GRPO). Experimental results demonstrate that our 8B model generalizes across three unseen multimodal memory systems, outperforming Qwen3-VL-32B and approaching GPT-5-mini.
