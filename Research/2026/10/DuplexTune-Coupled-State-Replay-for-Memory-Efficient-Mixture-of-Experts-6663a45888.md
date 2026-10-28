---
title: "DuplexTune: Coupled-State Replay for Memory-Efficient Mixture-of-Experts Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36009"
tags: ["DuplexTune", "MoE适配", "状态回放"]
---

# DuplexTune: Coupled-State Replay for Memory-Efficient Mixture-of-Experts Adaptation

DuplexTune通过耦合状态回放适配MoE模型，在单卡降低峰值内存并保持一定任务性能。

[阅读原文](https://arxiv.org/abs/2610.36009)

## 内容

arXiv:2610.36009v1 Announce Type: cross
Abstract: Sparse expert execution does not remove the stored states needed to adapt a mixture-of-experts language model. We present DuplexTune, a framework for replaying coupled hidden states through pretrained attention and expert modules. Trainable width bridges connect two residual streams to the backbone. Bridge warm-up precedes backbone adaptation, with router weights kept frozen. We analyze the implicit state-recovery equation and identify the convergence and replay conditions needed for reconstruction. On Qwen1.5-MoE-A2.7B, the single-H800 evaluation reports 38.8 GB peak memory, versus 64.8 GB for supervised fine-tuning with checkpointing, and throughput of 25.1 versus 19.9 samples/s. DuplexTune achieves 67.2% MMLU, 75.6% GSM8K, and 7.69 MT-Bench, with a weaker multilingual score than the checkpointed baseline. The results characterize a configuration-dependent tradeoff among state storage, throughput, and adaptation quality.
