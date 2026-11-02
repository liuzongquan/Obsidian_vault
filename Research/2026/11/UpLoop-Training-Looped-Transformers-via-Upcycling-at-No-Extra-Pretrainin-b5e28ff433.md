---
title: "UpLoop: Training Looped Transformers via Upcycling at No Extra Pretraining Compute"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41720"
tags: ["UpLoop", "循环Transformer", "upcycling"]
---

# UpLoop: Training Looped Transformers via Upcycling at No Extra Pretraining Compute

提出UpLoop预训练方案，在参数量、token与FLOPs与稠密基线一致下训练循环Transformer，1.3B上22项任务均分从22.99升至27.52。

[阅读原文](https://arxiv.org/abs/2610.41720)

## 内容

arXiv:2610.41720v1 Announce Type: cross
Abstract: Looped language models can strengthen reasoning through repeated computation with shared weights, increasing execution depth without adding independent parameters. However, each additional pass increases training floating-point operations (FLOPs), making these gains more expensive to obtain. To address this cost, we propose UpLoop, a pretraining schedule that uses upcycling to train looped Transformers while exactly matching a standard dense baseline in final parameter count, total training tokens, and training FLOPs. Specifically, UpLoop begins with a shallow Transformer, progressively grows its depth by copying learned layers, and uses the computation saved early to support repeated execution of a shared middle block later in training. Experiments across model scales show improvements in language modeling and downstream performance, with the average score across 22 downstream tasks increasing from 22.99 to 27.52 at 1.3B parameters. These gains also extend to mathematical reasoning after supervised fine-tuning.
