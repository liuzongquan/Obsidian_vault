---
title: "Knowledge-Preserving LLM Architecture Standardization: Analytic Normalizer Mapping with Equal-Size Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.25676"
tags: ["架构标准化", "RMSNorm", "等规模蒸馏"]
---

# Knowledge-Preserving LLM Architecture Standardization: Analytic Normalizer Mapping with Equal-Size Distillation

提出KEPT流程把异构模型标准化为Llama模板，含免训练LayerNorm到RMSNorm初始化与等规模蒸馏，转换后性能与源模型相差1分内。

[阅读原文](https://arxiv.org/abs/2605.25676)

## 内容

arXiv:2605.25676v2 Announce Type: replace
Abstract: Competent pretrained LLMs are often locked into architectures that mainstream tooling no longer supports, which strands their knowledge. The conventional remedy, uptraining, needs heavy compute plus a corpus covering everything the model knows. We study a common class of such conversions, architecture standardization, converting a model's normalization layers and interface to the Llama-family template while preserving dimensions, tokenizer, and attention layout. Our KEPT combines direct parameter copying, a training-free LayerNorm-to-RMSNorm initialization (OPM) that is near-optimal under activation assumptions we verify on three models, and standard equal-size distillation from the frozen source, without access to the source model's pretraining corpus. Converted from Orion-14B with ~123M tokens in four A100-days, Llamion stays within one point of the source's H6 average and MT-Bench score, shows no significant difference on Korean MMLU, HumanEval, or MBPP, and enters a Korean leaderboard closed to the custom-loader source, where its 66.87% KoMMLU accuracy exceeds the next-best similar-size entry by more than seven points at submission time. In controlled runs, the default normalizer initialization fails to recover the model under the same budget, and both FLOPs-matched uptraining and sequence-level distillation trail on MT-Bench.
