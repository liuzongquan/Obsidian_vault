---
title: "UniMem: Unifying Visual and Textual Memory in VLAs for Non-Markovian Tasks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.22869"
tags: ["UniMem", "VLA记忆", "非马尔可夫"]
---

# UniMem: Unifying Visual and Textual Memory in VLAs for Non-Markovian Tasks

提出UniMem在单一骨干下统一视觉与文本记忆，仿真成功率93.4%、真机80.0%，优于分层VLM-VLA基线。

[阅读原文](https://arxiv.org/abs/2608.22869)

## 内容

arXiv:2608.22869v2 Announce Type: replace-cross
Abstract: While Vision-Language-Action (VLA) models have leveraged internet-scale pretraining and task-specific finetuning to achieve strong performance on long-horizon tasks, they often struggle with non-Markovian tasks that require memory. Existing approaches to memory typically involve additional Vision-Language-Models (VLMs) for long-term memory management, introducing a memory bottleneck and a fractured training pipeline. Conditioning on multiple historical frames can provide the VLA with access to more descriptive features of past scenes, but can degrade performance if frames are chosen at arbitrary, fixed intervals. To address these limitations, we present UniMem, a framework that unifies high-level visual and textual memory and low-level control under one backbone. UniMem employs an event classifier to initiate textual and visual memory updates, a keyframe encoder for dense visual memory, and a keyframe caching technique to minimize overhead during policy rollouts. We evaluate UniMem across five simulation and four hardware tasks targeting sequential and spatial memory, demonstrating that our unified, single-model system outperforms fixed-interval image sampling baselines (93.4% vs. 68.2%) in simulation and hierarchical VLM-VLA baselines (80.0% vs. 43.5%) in hardware, while offering faster inference and a simple training pipeline for easy adoption. Project website: https://losterberg3.github.io/unimem-vla/
