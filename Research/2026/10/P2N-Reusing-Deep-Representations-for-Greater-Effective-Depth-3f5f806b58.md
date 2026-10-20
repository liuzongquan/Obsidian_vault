---
title: "P2N: Reusing Deep Representations for Greater Effective Depth"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25076"
tags: ["P2N", "计算深度", "GSM8K"]
---

# P2N: Reusing Deep Representations for Greater Effective Depth

提出P2N复用上一token深层表示增加有效计算深度，1.5B模型GSM8K准确率提升超10个百分点且解码延迟基本不变。

[阅读原文](https://arxiv.org/abs/2610.25076)

## 内容

arXiv:2610.25076v1 Announce Type: new
Abstract: Mathematical problem solving and autonomous agents are increasingly important applications of language models, demanding stronger reasoning capabilities. Computational depth is a key resource for such reasoning, but adding model layers increases both training and inference costs, while test-time scaling incurs substantial additional inference computation. We introduce P2N (Previous to Next), which reuses the previous token's deep representations, already available during generation, to increase effective computational depth with negligible decoding overhead. Specifically, P2N adds the previous token's deep hidden state to the current token's shallow representation, allowing subsequent layers to build on previously completed deep computation. This recurrence extends effective computational depth across tokens, while introducing only a single vector addition per decoding step. We train the recurrence using parallel Jacobi updates restricted to a middle-layer core. Experiments with Qwen-style models show that, at 1.5B parameters, P2N improves GSM8K accuracy by over 10 percentage points under both zero-shot and few-shot prompting, with nearly unchanged decoding latency. The benefits also extend to language modeling and average performance on general downstream benchmarks. on general downstream benchmarks.
