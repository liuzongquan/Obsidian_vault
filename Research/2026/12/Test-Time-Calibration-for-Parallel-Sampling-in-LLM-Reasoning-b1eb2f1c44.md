---
title: "Test-Time Calibration for Parallel Sampling in LLM Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.15674"
tags: ["CarBoN", "测试时校准", "并行采样"]
---

# Test-Time Calibration for Parallel Sampling in LLM Reasoning

提出CarBoN用验证反馈校准logits，相同准确率下rollout减少最多4倍。

[阅读原文](https://arxiv.org/abs/2510.15674)

## 内容

arXiv:2510.15674v2 Announce Type: replace-cross
Abstract: Allocating more computation during inference time (test-time scaling) improves language model accuracy, especially for reasoning tasks. However, test-time scaling methods often show diminishing returns as the inference budget increases. In parallel sampling with a verifier, the resulting feedback is typically used only to select among completed candidates. To improve rollout efficiency, we introduce a general Test-Time Calibration framework (TTC) that uses scored exploratory samples to fit an input-specific logit transformation for subsequent generation while keeping the LLM weights frozen. Within this framework, CarBoN (Calibrated Best-of-$N$) uses the same verifier, $N$ generator rollouts, and $N$ verifier evaluations as Best-of-$N$, while additionally optimizing an input-specific temperature and shift vector on cached logits. We provide an analysis connecting verifier enrichment and sufficient calibration to higher per-rollout correctness and reduced rollout sample complexity. Experiments on MATH-500 and AIME-2024 show that CarBoN improves rollout efficiency, with up to $4\times$ fewer rollouts to reach the same accuracy, while often achieving higher accuracy under fixed budgets. We also analyze the complementary roles of the temperature parameter and the shift vector in balancing output diversity and correctness, and demonstrate TTC on a representative step-wise decoding method, beam search.
