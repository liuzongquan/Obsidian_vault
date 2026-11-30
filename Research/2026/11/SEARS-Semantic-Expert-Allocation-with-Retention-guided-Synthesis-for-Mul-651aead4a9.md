---
title: "SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36074"
tags: ["SEARS", "持续指令微调", "专家分配"]
---

# SEARS: Semantic Expert Allocation with Retention-guided Synthesis for Multimodal Continual Instruction Tuning

SEARS按指令语义分配或复用LoRA专家，并用保留引导合成缓解多模态持续指令微调干扰。

[阅读原文](https://arxiv.org/abs/2611.36074)

## 内容

arXiv:2611.36074v1 Announce Type: new
Abstract: Real-world vision--language applications require multimodal large language models to continually adapt to new domains and instruction requirements. Multimodal continual instruction tuning must preserve both visual understanding and adherence to earlier instruction-defined task goals and response requirements. Expert-based adaptation can mitigate inter-task interference by retaining task-specific capabilities in separate modules. Instructions provide a natural cue for selecting these modules. However, we observe that most tasks have distinct instruction semantics, whereas some exhibit substantial overlap, making instruction-based selection between task-specific experts ambiguous. The challenge is therefore to organize experts according to instruction semantics while preserving earlier functions when experts are reused for new tasks. To address this challenge, we propose Semantic Expert Allocation with Retention-guided Synthesis (SEARS), which combines instruction-guided expert allocation with post-training adaptive synthesis. It retains task-specific instruction prototypes while selectively allocating or reusing projector-- Low-Rank Adaptation (LoRA) experts, termed logical roots, based on instruction similarity. For reused roots, Adaptive Retention Synthesis (ARS) combines historical and newly adapted effective LoRA weights, incorporating new-task adaptation while limiting interference with previously learned capabilities. Relative weight amplitudes determine the initial update proportion for each weight, and change confidence adjusts the retained fraction based on the strength of the change relative to an empirical module-wise scale. Truncated SVD restores the prescribed rank, and ARS adds no learnable parameters or stored importance statistics.
