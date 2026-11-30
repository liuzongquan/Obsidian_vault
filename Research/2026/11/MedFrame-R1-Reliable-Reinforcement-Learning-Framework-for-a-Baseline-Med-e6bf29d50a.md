---
title: "MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36732"
tags: ["MedFrame-R1", "医学MLLM", "强化学习"]
---

# MedFrame-R1: Reliable Reinforcement Learning Framework for a Baseline Medical MLLM with Multimodal Reasoning

MedFrame-R1开源医学多模态强化学习框架，针对奖励组无信息、奖励利用和评测偏差提出四组件。

[阅读原文](https://arxiv.org/abs/2611.36732)

## 内容

arXiv:2611.36732v1 Announce Type: new
Abstract: Reinforcement learning (RL) with rewards from LLM judges is increasingly used to improve medical multimodal large language models (MLLMs), yet the reliability and reproducibility of these pipelines remain insufficiently examined. We identify four fundamental limitations: uninformative reward groups when sampled answers receive identical scores, reward exploitation through listing multiple possible answers or repetitive reasoning, insufficient domain knowledge in the starting model, and evaluation bias from reliance on a single judge. We introduce MedFrame-R1, an open-source framework in an effort to make medical MLLM reinforcement learning more reliable and reproducible. MedFrame-R1 measures and addresses the aforementioned limitations of existing medical MLLMs through four complementary components: dynamic sampling based on judge decisions, an embedding gate and length reward to discourage reward exploitation, a supervised cold start with chain-of-thought (CoT) reasoning, and an evaluation protocol. In a fair comparison with state-of-the-art (SoTA) medical MLLMs, averaged over the 4B and 8B/9B variants and 17 medical benchmarks, MedFrame-R1 achieves 1.5 macro and 3.3 micro average points over the existing SoTA on Qwen3-VL, and 3.0 macro and 5.2 micro average points over Qwen3.5, where only its RL stage is used. Code and models are publicly available at https://github.com/shayan137/MedFrame-R1.
