---
title: "MMKG-R1: Constructing Multimodal Knowledge Graphs via Reinforcement Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19341"
tags: ["多模态知识图谱", "强化学习", "MMKG-R1"]
---

# MMKG-R1: Constructing Multimodal Knowledge Graphs via Reinforcement Learning

提出MMKG-R1以质量感知奖励通过RL训练MLLM构建多模态知识图谱，提升下游问答准确率。

[阅读原文](https://arxiv.org/abs/2610.19341)

## 内容

arXiv:2610.19341v1 Announce Type: new
Abstract: Multimodal knowledge graphs (MMKGs) organize information across different modalities to support multimodal Graph Retrieval-Augmented Generation (RAG), which aims to improve the performance of multimodal large language models (MLLMs). The effectiveness of these multimodal Graph RAG methods largely depends on the quality of the constructed MMKGs. However, most existing methods construct MMKGs without explicit guidance on graph quality, while reinforcement learning (RL)-based methods that rely on final-answer correctness may provide only indirect feedback on MMKG quality. To address these limitations, we propose MMKG-R1, a novel MMKG-quality-driven RL framework for training an MLLM as a multimodal knowledge constructor. To be specific, MMKG-R1 introduces multiple quality-aware rewards to directly evaluate both the quality of information extracted from individual knowledge sources and the quality of the assembled MMKG. These rewards are then used to guide the RL training. Experiments across multiple datasets show that MMKG-R1 constructs MMKGs that improve downstream question-answering accuracy.
