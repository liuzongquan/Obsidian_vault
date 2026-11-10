---
title: "Reliable Chain-of-Thought via Prefix Consistency"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07654"
tags: ["前缀一致性", "CoT", "自一致性"]
---

# Reliable Chain-of-Thought via Prefix Consistency

提出前缀一致性信号，通过截断CoT并重新生成观察答案复现率来加权投票，在五个模型和四个基准上以最多21倍更少token达到多数投票准确率。

[阅读原文](https://arxiv.org/abs/2605.07654)

## 内容

arXiv:2605.07654v2 Announce Type: replace-cross
Abstract: Large language models often improve accuracy on reasoning tasks by sampling multiple chain-of-thought (CoT) traces and aggregating them with majority voting, a test-time technique called self-consistency. When we truncate a CoT partway through and regenerate the remainder, we observe that traces with correct answers reproduce their original answer more often than traces with wrong answers. We use this difference as a reliability signal, prefix consistency, that weights each candidate answer by how often it reappears under regeneration. It requires no access to token log-probabilities or self-rating prompts. Across five reasoning models and four math and science benchmarks, prefix consistency is the best correctness predictor in most settings, and reweighting votes by this signal reaches the plateau accuracy of majority voting with up to $21\times$ fewer tokens (median $4.6\times$). Our code is available at https://github.com/naoto-iwase/prefix-consistency.
