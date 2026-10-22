---
title: "ALIAS: Evaluating Performance and Memorization in LLM-Written TLA+ Specifications"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29767"
tags: ["TLA+", "记忆化", "标识符重命名"]
---

# ALIAS: Evaluating Performance and Memorization in LLM-Written TLA+ Specifications

用TLA+模型检查器检验标识符重命名去记忆化方法，发现分数下降混合了记忆、名称评分和新名称成本。

[阅读原文](https://arxiv.org/abs/2610.29767)

## 内容

arXiv:2610.29767v1 Announce Type: new
Abstract: Memorization inflates the benchmark scores of large language models (LLMs), since a model can reproduce answers it saw in training. Researchers test for it with consistent identifier renaming (CIR), which gives every identifier in a task a new name, and treat a lower score on the renamed task as evidence of recall. We test this method on the Temporal Logic of Actions Plus (TLA+) language, whose model checker acts as an oracle by confirming whether a renamed task preserves the exact behaviors of the original. Across 111 TLA+-Bench tasks, renaming lowers the correctness of Claude Opus 4.8 from 28% to 18% and of GPT-5 from 9% to 7%. Most of this decrease comes from how the test grades, which requires exact names that most descriptions never state. Grading by behavior shrinks the decrease to about 3 percentage points for Opus 4.8 and to 0 for GPT-5. In two model families fine-tuned on disjoint halves of the tasks, renaming removes about half of the training gain in likelihood and costs 4.9 percentage points (Qwen) and 1.3 percentage points (Gemma) on unseen tasks. A lower score after renaming therefore mixes memorization, name-based grading, and the cost of new names.
