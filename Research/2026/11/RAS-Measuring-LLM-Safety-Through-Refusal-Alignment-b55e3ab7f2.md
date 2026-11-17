---
title: "RAS: Measuring LLM Safety Through Refusal Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.25750"
tags: ["RAS", "拒答方向", "安全评测"]
---

# RAS: Measuring LLM Safety Through Refusal Alignment

提出基于表征的拒答对齐分数RAS，与行为攻击成功率相关系数0.934，评测提速3.2-80.5倍。

[阅读原文](https://arxiv.org/abs/2606.25750)

## 内容

arXiv:2606.25750v2 Announce Type: replace-cross
Abstract: Repeated safety evaluation of open-weight large language models requires generating and judging responses for many related checkpoints. We introduce RAS (Refusal Alignment Score), a representation-based, reference-relative indicator of harmful-request refusal computed by the five-stage SafeVec procedure. SafeVec extracts layer-wise refusal directions from an aligned reference model, measures their alignment in related targets, and calibrates a score from 0 to 100 using behavioral attack success rates (ASR) from reference and calibration models. Subsequent target scoring uses input forward passes alone. Across 18 held-out variants from the Llama, Gemma, and Qwen families, RAS correlates with $100(1-\mathrm{ASR})$ (Pearson 0.934, Spearman 0.851) and achieves 83.0% pairwise ordering agreement. Across five prompt configurations for the Llama reference, directions have mean cosine similarity 0.939. With calibration ASR already available, setup-inclusive evaluation of five targets achieves a speedup of 3.2 to 80.5 times over the specified behavioral protocol. These results support refusal alignment as an efficient signal for screening related checkpoints and prioritizing behavioral audits.
