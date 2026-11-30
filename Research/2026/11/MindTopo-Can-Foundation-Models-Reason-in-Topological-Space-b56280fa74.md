---
title: "MindTopo: Can Foundation Models Reason in Topological Space?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.11900"
tags: ["MindTopo", "拓扑推理", "多模态基准"]
---

# MindTopo: Can Foundation Models Reason in Topological Space?

发布基于认知科学与形式拓扑的拓扑直觉基准MindTopo（核心集3900例、扩展集11035例），13个多模态大模型均呈现推理强于规划，SFT+RL可显著提升。

[阅读原文](https://arxiv.org/abs/2609.11900)

## 内容

arXiv:2609.11900v3 Announce Type: replace
Abstract: Spatial reasoning depends on metric properties such as distance, angle, and shape, and on topological relations that remain invariant under continuous deformation. Cognitive science identifies these relations as foundational to spatial understanding, yet foundation-model evaluations largely focus on metric or viewpoint-dependent relations. We introduce MindTopo, a benchmark of topological intuition across five properties grounded in cognitive science and formal topology, namely continuity, separation, order, enclosure, and knots. MindTopo evaluates each property at two cognitive levels. Reasoning asks a model to identify topological relations or infer how they change. Planning instantiates a foundation model as a closed-loop agent whose policy selects environment actions. MindTopo provides a Core Set of 3,900 instances across 13 procedurally generated task types, split into an Easy and a Hard level, and an Extended Set of 11,035 original instances. On the Core Set, we benchmark 13 multimodal large language models (MLLMs), and every MLLM performs better on reasoning than on planning. On the Easy level, the strongest model trails humans in both reasoning and planning. On Qwen3-VL-2B-Instruct, supervised fine-tuning followed by reinforcement learning raises average reasoning accuracy from 14.24% to 51.53% and open-loop planning success from 0.20% to 6.33%. We also study agent configurations augmented with image and video generation and evaluate rollouts from seven video generative models in planning environments. Generated videos achieve final-state success in up to 35.2% of rollouts, yet none of the 1,890 evaluated video rollouts passes all process-validity checks.
