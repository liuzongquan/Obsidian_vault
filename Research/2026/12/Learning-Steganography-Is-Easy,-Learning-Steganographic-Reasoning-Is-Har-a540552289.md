---
title: "Learning Steganography Is Easy, Learning Steganographic Reasoning Is Hard"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.39838"
tags: ["隐写推理", "思维链监控", "SFT"]
---

# Learning Steganography Is Easy, Learning Steganographic Reasoning Is Hard

对比三种诱导方式下模型学习隐写推理、隐写消息与编码推理的难度，隐写推理最难且主要靠SFT习得。

[阅读原文](https://arxiv.org/abs/2609.39838)

## 内容

arXiv:2609.39838v2 Announce Type: replace
Abstract: Chain-of-thought monitoring as an approach for AI oversight and control is threatened by the possibility of steganographic reasoning, where LLMs conceal their reasoning inside innocuous-looking text. Two neighbouring capabilities, steganographic messaging (passing a concealed message) and encoded reasoning (reasoning in an illegible but unconcealed format), have already been shown to emerge under training pressures that occur in real pipelines, such as reinforcement learning against monitors. This suggests that steganographic reasoning too might arise as an unintended side effect of training. Here, we compare how easily models learn steganographic reasoning and these two neighbouring capabilities across three elicitation methods: reinforcement learning, in-context learning, and supervised fine-tuning (SFT). For most tasks, models learn steganographic reasoning only under SFT, while they learn steganographic messaging and encoded reasoning under all three elicitation methods. Even under SFT, steganographic reasoning requires on average at least 6.4 times as much training as messaging, and for several model-task combinations it is not learned at all. However, on cover tasks that make hiding information especially convenient, steganographic reasoning can be successfully learned under all three elicitation methods. Steganographic reasoning is thus much harder than steganographic messaging and encoded reasoning, and learning the latter two does not imply learning the former. Yet it lies within reach: an easy version is learned under every elicitation method, when the cover task is convenient for hiding information.
