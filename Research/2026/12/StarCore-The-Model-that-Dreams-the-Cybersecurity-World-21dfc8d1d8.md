---
title: "StarCore: The Model that Dreams the Cybersecurity World"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40560"
tags: ["StarCore", "网络安全世界模型", "状态链"]
---

# StarCore: The Model that Dreams the Cybersecurity World

面向网络安全的系统世界模型，用状态链监督微调与GRPO奖励，在状态链补全与安全分析达SOTA。

[阅读原文](https://arxiv.org/abs/2611.40560)

## 内容

arXiv:2611.40560v2 Announce Type: replace-cross
Abstract: We present StarCore, a next-generation world model designed to extend the world-model paradigm to cybersecurity. Building upon the capabilities of learning multimedia data in the system world, including code, commands, traffic, and agent traces, StarCore adopts the technique of system state chain learning to significantly improve the performance of understanding and analyzing the dynamic data streams behind diverse network systems. To advance the model in dynamic systems, we implement a new state-chain learning framework for system data that models system states with diverse benign and malicious behaviors and introduces three state-chain supervised fine-tuning tasks for system-world understanding. Furthermore, we propose a novel RL framework based on GRPO algorithms with state-chain rewards that further improves the quality of understanding system state chains and reasoning for security analysis. Through these innovations, StarCore achieves state-of-the-art performance on state chain completion, prediction, and security analysis tasks. Most critically, StarCore demonstrates unprecedented capability in understanding dynamic real-world system information streams, surpassing traditional foundation models that rely on simple QA reasoning for cybersecurity. Code, models, and more information are available at https://github.com/metaordo/StarCore.
