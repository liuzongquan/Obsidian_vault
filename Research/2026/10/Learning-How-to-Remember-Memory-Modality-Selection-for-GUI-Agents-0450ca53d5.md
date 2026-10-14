---
title: "Learning How to Remember: Memory Modality Selection for GUI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17928"
tags: ["SwitchMem", "GUI Agent", "记忆模态"]
---

# Learning How to Remember: Memory Modality Selection for GUI Agents

提出SwitchMem路由框架动态选择文本或视觉记忆表示，发现记忆偏好强烈依赖步骤。

[阅读原文](https://arxiv.org/abs/2610.17928)

## 内容

arXiv:2610.17928v1 Announce Type: new
Abstract: Recent advances in vision-language models (VLMs) have substantially improved the capabilities of GUI agents, while memory augmentation has emerged as a promising approach for reusing knowledge from past interactions. However, existing memory augmented GUI agents typically adopt a fixed representation strategy, providing retrieved experience as a static modality. It remains unclear whether a single memory modality is consistently optimal, or how modality preference changes across interaction steps. In this work, we conduct a systematic study of memory modality in VLM based GUI agents. Across GUI benchmarks, we find that the preferred memory representation is strongly step dependent. Motivated by the finding, we introduce \textbf{SwitchMem}, a routing framework that dynamically selects between textual and visual memory representations at each step. Across three GUI benchmarks, SwitchMem outperforms memory augmented baselines that rely on static memory representations. Our findings validate our claim that memory modality is a step dependent decision rather than a fixed design choice. Code and project resources are available at https://txxnrd.github.io/switchmem
