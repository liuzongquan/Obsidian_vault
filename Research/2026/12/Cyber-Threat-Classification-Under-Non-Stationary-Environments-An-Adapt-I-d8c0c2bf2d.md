---
title: "Cyber Threat Classification Under Non-Stationary Environments: An Adapt In-Context Learning (Adapt-ICL) Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00300"
tags: ["Adapt-ICL", "威胁分类", "上下文学习"]
---

# Cyber Threat Classification Under Non-Stationary Environments: An Adapt In-Context Learning (Adapt-ICL) Approach

提出Adapt-ICL，用时间全局记忆与混合检索适应非平稳网络威胁分类。

[阅读原文](https://arxiv.org/abs/2612.00300)

## 内容

arXiv:2612.00300v1 Announce Type: cross
Abstract: Pretrained large language models (LLMs) have demonstrated significant potential for cybersecurity analytics; however, evolving threat behaviors and shifting data distributions can undermine their reliability following deployment. Most existing adaptation methods require continual parameter updates, whereas retrieval-based in-context learning typically assumes that historical demonstrations remain representative over time. To overcome these challenges, Adapt-ICL is introduced as an inference-time adaptation framework that integrates Temporal Global Memory Evolution with Memory-Conditioned Hybrid Retrieval, while maintaining a frozen pretrained LLM backbone. Adapt-ICL is evaluated on the EMBER2024 malware benchmark using six general-purpose and cybersecurity-specific LLMs. Experimental results indicate that Adapt-ICL surpasses existing ICL-based approaches on Accuracy across all six LLMs and on Macro-F1 for five of the six, reduces the performance gap with continual fine-tuning, and sustains stable performance across sequential temporal intervals. These results underscore the effectiveness of memory-guided inference-time adaptation for robust cyber threat classification in non-stationary operational environments.
