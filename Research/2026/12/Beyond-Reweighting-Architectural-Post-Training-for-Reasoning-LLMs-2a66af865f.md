---
title: "Beyond Reweighting: Architectural Post-Training for Reasoning LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02014"
tags: ["APT", "架构后训练", "推理LLM"]
---

# Beyond Reweighting: Architectural Post-Training for Reasoning LLMs

提出架构后训练APT，冻结骨干并插入新模块改造预训练计算图；示例将长上下文推理模型变为单步决策模型或循环推理器。

[阅读原文](https://arxiv.org/abs/2612.02014)

## 内容

arXiv:2612.02014v1 Announce Type: new
Abstract: Adaptation of reasoning language models is dominated by data-driven post-training: parameter reweighting tunes the values of existing parameters and harness adaptation tunes the surrounding scaffold, but neither changes what the model computes. We propose Architectural Post-Training (APT), a post-training paradigm whose primary free variable is the architecture rather than the data: APT rewires the pretrained computation graph in place, freezes the backbone, and trains only the inserted modules, preserving the world knowledge and behavioral conventions acquired during pretraining and post-training while costing orders of magnitude less data and compute than training a new architecture from scratch. We validate the paradigm on two model families that are otherwise trained from scratch. Attaching a decision head to a long-context reasoning model turns it into an instant decision model that emits explicit probabilities over a small action set in a single step, replacing verbose chain-of-thought generation with committed decisions. Splitting the Transformer into three stages and iterating a frozen middle core a variable number of times turns it into a looped reasoner, trading explicit chain-of-thought tokens for latent computation. These instantiations are evidence for the paradigm, not its definition. We separate the loosely related work that circulates under the "System One model" and "Recursive Language model" labels, formulate APT as constrained adaptation of new modules, specify an evaluation protocol on a public leaderboard and on SWE-bench Verified in both wall-clock time and token consumption, and provide a reference implementation.
