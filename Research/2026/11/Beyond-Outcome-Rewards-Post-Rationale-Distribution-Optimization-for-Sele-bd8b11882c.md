---
title: "Beyond Outcome Rewards: Post-Rationale Distribution Optimization for Selective Prediction in Reasoning Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38850"
tags: ["PRDO", "选择性预测", "推理模型"]
---

# Beyond Outcome Rewards: Post-Rationale Distribution Optimization for Selective Prediction in Reasoning Models

提出PRDO对每条推理链后的答案分布施加proper score，在MMLU-Pro上改善Brier分数、错误排序与选择性准确率。

[阅读原文](https://arxiv.org/abs/2609.38850)

## 内容

arXiv:2609.38850v2 Announce Type: replace
Abstract: Reasoning models are trained to produce correct answers, yet selective deployment requires ranking which answers to accept or defer, and outcome-reward training does not directly optimize the post-rationale distribution used for that decision. We identify two mismatches: expected correctness is mode-seeking rather than distribution-eliciting, and scoring an average across rationales rewards disagreement unavailable to a single-rationale decision. We introduce Post-Rationale Distribution Optimization (PRDO), which applies a proper score to the answer distribution after each sampled rationale, without target rationales or separate confidence labels. Across four 0.6--3.8-billion-parameter models on MMLU-Pro, PRDO improves Brier score, error ranking and secondary accuracy relative to budget-matched, temperature-scaled GRPO. At 20\% realized error, oracle coverage rises by \npj{Q3a\_vs\_grpo.qwen3-0.6b.mp.oracle\_cov@0.2.ppabs}--\npj{Q3a\_vs\_grpo.phi-4-mini.mp.oracle\_cov@0.2.ppabs} percentage points, and ranking gains transfer to unseen tasks. Matched controls identify proper, per-rationale scoring as the active design choices, while verification tasks show the boundary: better selective ranking can coexist with lower full-coverage accuracy. Code is available at https://github.com/ZimmyGao/openjev-rlcd
