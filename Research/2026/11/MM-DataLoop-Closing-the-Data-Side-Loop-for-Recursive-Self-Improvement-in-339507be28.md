---
title: "MM-DataLoop: Closing the Data-Side Loop for Recursive Self-Improvement in MLLM Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29254"
tags: ["MM-DataLoop", "MLLM后训练", "数据闭环"]
---

# MM-DataLoop: Closing the Data-Side Loop for Recursive Self-Improvement in MLLM Post-Training

提出数据侧递归自改进流程MM-DataLoop，在Qwen3.5-0.8B上34轮迭代使五基准均值63.04，较零样本提升5.32点。

[阅读原文](https://arxiv.org/abs/2611.29254)

## 内容

arXiv:2611.29254v1 Announce Type: new
Abstract: Recursive self-improvement (RSI) offers a path toward improving models through repeated evaluation and revision. We study its data side in multimodal language model (MLLM) post-training, where heterogeneous operations and cross-round evidence must be coordinated. MMDataLoop organizes data interventions into five operation families and connects them through an Observe-Diagnose-Plan-Execute-Verify-Reflect cycle with shared rule memory. Across 34 candidate rounds on Qwen3.5-0.8B and five benchmarks, we hold the base initialization, shared training schedule and evaluation protocol fixed while varying data recipes. The five-benchmark mean reaches 63.04 at R33, up 5.32 points from the zero-shot baseline; R29, R32, and R33 form a close top cluster within 0.09 points. In eightcandidate comparisons, guided search reaches the preselected target in six candidates and identifies the top observed candidate, while random arms show higher means and lower dispersion. The selected R29 recipe also scores above two full-pool baselines under the same epoch schedule. Together, these findings establish MM-DataLoop as a traceable workflow and provide an empirical basis for studying how data-side decisions shape outcomes across MLLM post-training recipes.
