---
title: "Rethinking On-Policy Self-Distillation for Thinking Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.05184"
tags: ["OPSD", "思维模型", "自蒸馏退化"]
---

# Rethinking On-Policy Self-Distillation for Thinking Models

发现特权上下文在策略自蒸馏反而损害思维模型，五个Qwen3/OLMo模型上avg@16准确率相对下降最多17%。

[阅读原文](https://arxiv.org/abs/2607.05184)

## 内容

arXiv:2607.05184v2 Announce Type: replace
Abstract: On-policy self-distillation (OPSD) is a promising approach to recursive self-improvement. In this setting, a model acts as its own teacher when augmented with privileged information, such as a solution to a math problem. Thinking models seem especially well positioned to teach themselves this way, since they can deliberate, verify, and self-correct. Surprisingly, we show that OPSD degrades thinking models on long reasoning traces: across five Qwen3 and OLMo thinking models evaluated on AIME24, AIME25, and HMMT25, privileged-context distillation causes a relative drop of up to 17\% in avg@16 accuracy. The degradation scales with the amount of privileged context withheld from the student and is most pronounced at long rollout budgets, where thinking models otherwise obtain their largest gains. This failure mode extends to distillation from a larger, privileged teacher: on-policy distillation (OPD) improves thinking models, but privileged OPD reverses these gains. Our diagnostics suggest that privileged teacher context reshapes learning at high-entropy forking positions, i.e., rollout positions where multiple continuations remain plausible and may lead to different reasoning paths. Privileged context lowers fork rates in thinking-model rollouts but not in instruction-tuned model rollouts, which may explain the observation that OPSD training helps instruct models more reliably than thinking models.At self-correction branches, privileged OPD penalizes sampled reconsideration tokens that vanilla OPD supports. Consistent with this, thinking models trained with a privileged teacher produce fewer verification, backtracking, and hedging markers, even after length normalization. These findings indicate that applying self-distillation methods to strong thinking models requires further consideration of token-level signal---especially around tokens related to correction and crucial reasoning steps.
