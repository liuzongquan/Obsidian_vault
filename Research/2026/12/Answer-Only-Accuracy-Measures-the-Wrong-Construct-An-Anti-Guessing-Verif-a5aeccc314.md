---
title: "Answer-Only Accuracy Measures the Wrong Construct: An Anti-Guessing Verification-Gap Protocol for Trustworthy Olympiad-Math Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02543"
tags: ["验证差距", "奥数评测", "Numina"]
---

# Answer-Only Accuracy Measures the Wrong Construct: An Anti-Guessing Verification-Gap Protocol for Trustworthy Olympiad-Math Evaluation

提出验证差距指标与过滤流程，构建881题Numina-HARD-guess，相对猜测差距21.4%。

[阅读原文](https://arxiv.org/abs/2612.02543)

## 内容

arXiv:2612.02543v1 Announce Type: new
Abstract: Answer-only accuracy is the default protocol for LLM math evaluation, but on olympiad problems it measures the wrong construct: a model can produce the correct final answer without any valid derivation, so answer-match scores reasoning it never performed. We make this measurement failure explicit through the per-problem verification gap (answer-only accuracy minus graded solution correctness) and introduce a simple, low-cost multi-stage filtering pipeline that, applied to any candidate pool of olympiad-style problems, removes problems susceptible to answer-only guessing and retains only those for which it is hard to guess the answer without completing the full proof. Applying our pipeline to 4,000 NuminaMath-1.5 olympiad problems across two disjoint runs (1,000 and 3,000 candidates), we create Numina-HARD-guess, a benchmark of N=881 problems. We adopt the relative verification gap as the headline metric: the per-problem answer-only accuracy minus solution-correctness accuracy (the mean of three judges >6.5/7 and the answer being correct), normalized by answer-only accuracy and averaged per model. On 8 held-out comparable-tier models, the relative gap on Numina-HARD-guess is 21.4% (bootstrap 95% CI [18.2%, 24.6%]), roughly half the 41.74% AIME 1983-2024 baseline; the two independent runs yield 20.8% and 21.0%, with all 8 models well below the AIME baseline. The triple-judge consensus aggregator is validated against N=200 IMO-GradingBench human-graded examples (aggregate Pearson r=0.820, Cohen kappa@5=0.677), with high binary inter-judge agreement at the 6.5 cutoff (Fleiss kappa=0.87). We release Numina-HARD-guess, the per-stage easy-to-guess pools as transparency artifacts, and the full reproducible filtering pipeline, at a total compute cost of roughly $1,100.
