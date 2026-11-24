---
title: "Precision-Aware Learning Rate Transfer Across Block Count in LLM Post-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31166"
tags: ["TipSweep", "学习率迁移", "BF16"]
---

# Precision-Aware Learning Rate Transfer Across Block Count in LLM Post-Training

提出TipSweep仅训练最后k0块搜索学习率并给出精度相关缩放规则，FP32主权重下最优学习率约按k^-1缩放，BF16下按k^-1/2。

[阅读原文](https://arxiv.org/abs/2611.31166)

## 内容

arXiv:2611.31166v1 Announce Type: cross
Abstract: The post-training of pretrained large language models, including supervised finetuning (SFT), direct preference optimization (DPO), and reinforcement learning with verifiable reward (RLVR), is very sensitive to the learning rate, and tuning it through grid search is costly in both computation and memory. In this work, we propose \textbf{TipSweep}, a method to transfer the learning rate across the number of trainable transformer blocks. To do so efficiently, we search for the best learning rate by training only the last $k\_0$ blocks (in our experiments, typically $k\_0=1$), and provide scaling rules that predict the optimal learning rate when training any set of $k$ blocks, including when $k=L$ (the full transformer). Across experiments with models ranging from 1 to 7 billion parameters, we observe that the optimal learning rate follows precision-dependent scaling rules: the optimal rate scales approximately as $k^{-1}$ with float32 (FP32) master weights, but as $k^{-1/2}$ when updates are applied directly to bfloat16 (BF16) weights without a master copy. We explain both rules using an analytical model that accounts for update rounding, under assumptions supported by profiling experiments. Finally, we develop two prototypes of the learning rate search for a 6.7-billion-parameter model. The first fits the search on a single consumer GPU with 16 GiB of memory. The second speeds up the search on a high-end GPU by evaluating all candidate learning rates in a single pass over the data, so that a five-candidate search takes about half the GPU hours of one full-depth ($k=L$) run.
