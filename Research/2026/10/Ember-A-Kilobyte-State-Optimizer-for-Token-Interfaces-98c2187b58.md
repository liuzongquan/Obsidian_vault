---
title: "Ember: A Kilobyte-State Optimizer for Token Interfaces"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.01455"
tags: ["Ember优化器", "词嵌入", "LM-head"]
---

# Ember: A Kilobyte-State Optimizer for Token Interfaces

提出Ember优化器，仅需千字节状态即可优化LLM词嵌入与LM-head，预训练验证损失较AdamW降低0.08-0.09 nats。

[阅读原文](https://arxiv.org/abs/2607.01455)

## 内容

arXiv:2607.01455v4 Announce Type: replace-cross
Abstract: Language models learn continuous programs over discrete symbols, with the embedding table and LM-head acting as the read/write interface between them. We show that this interface has gradient geometry distinct from dense hidden weights which can be exploited to improve the Pareto frontier across supervised finetuning, RL, and pretraining, while only utilizing kilobytes of optimizer state. We introduce Ember, a lightweight optimizer for embedding and LM-head matrices that utilizes $\mathcal{O}(V + D)$ optimizer VRAM, instead of Adam's $\mathcal{O}(2VD)$, and forgoes the need to shard both token table optimizer states. On 50k-step pretraining across two datasets and three paired seeds, Ember lowers val loss by 0.08-0.09 nats relative to tuned AdamW; we also provide empirical evidence that Ember scales across batch size and parameter count. Finally, we provide a distributed Ember implementation that merges cleanly with existing ZeRO/FSDP setups.
