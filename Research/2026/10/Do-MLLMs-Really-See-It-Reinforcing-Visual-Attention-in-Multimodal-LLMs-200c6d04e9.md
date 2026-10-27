---
title: "Do MLLMs Really See It: Reinforcing Visual Attention in Multimodal LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.08241"
tags: ["SAYO", "视觉注意力", "强化学习"]
---

# Do MLLMs Really See It: Reinforcing Visual Attention in Multimodal LLMs

SAYO以区域级视觉注意力奖励做强化学习，纠正MLLM早期视觉错配的误差传播，多基准推理与感知均提升。

[阅读原文](https://arxiv.org/abs/2602.08241)

## 内容

arXiv:2602.08241v2 Announce Type: replace-cross
Abstract: While chain-of-thought (CoT) reasoning has substantially improved multimodal large language models (MLLMs) on complex reasoning tasks, existing approaches largely rely on long textual reasoning trajectories and provide limited mechanisms for learning stable visual attention policies. Our analysis shows that current MLLMs exhibit weak visual focus: early-stage visual misalignment is rarely corrected during subsequent reasoning, leading to error propagation and failed inferences. We argue that this limitation stems from inadequate credit assignment for visual attention during training. To address this issue, we propose SAYO, a visual reasoning model trained with a reinforcement learning (RL) framework that introduces a region-level visual attention-based reward. This reward explicitly aligns optimization signals with visually grounded reasoning steps, enabling the model to learn more reliable attention behaviors. Extensive experiments across multiple multimodal benchmarks demonstrate that SAYO consistently improves performance on diverse reasoning and perception tasks. Project is open at https://github.com/Cratileo/Sayo.
