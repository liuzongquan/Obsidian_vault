---
title: "EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02431"
tags: ["EvalOpt", "开放式评估器", "人类反馈"]
---

# EvalOpt: Evolving Evaluators for Open-Ended Tasks with Human Feedback

提出EvalOpt从人类反馈演化开放式任务评估器，保持基座权重固定；19个领域留出决定性对准确率69.6%，高于最强基线5.5点。

[阅读原文](https://arxiv.org/abs/2612.02431)

## 内容

arXiv:2612.02431v1 Announce Type: new
Abstract: Evaluating open-ended outputs requires task-dependent judgments across multiple aspects of quality that must be balanced in context. Existing proxy metrics and model-based evaluators do not consistently align with human preferences. Although humans can often identify the better of two outputs, converting those judgments into an effective evaluation procedure remains difficult. We present EvalOpt, a framework that evolves evaluators for open-ended tasks from human feedback while keeping base-model weights fixed. EvalOpt combines disagreement-based preference mining with depth-first evaluator evolution. It maintains a promising improvement direction across revisions until diagnostics support moving on or a rejection or resource limit is reached, while unsuccessful candidates guide further revisions without replacing the best evaluator retained on validation data. Across 19 domains, EvalOpt achieves 69.6% held-out decisive-pair accuracy, outperforming the initial Seed evaluator and GEPA, the strongest baseline, by 8.0 and 5.5 percentage points under matched feedback and search budgets. On four analysis domains, it exceeds fixed-patience continuation by 3.9 points, while preference mining improves over random sampling by 1.8 points in existing-label replay at the same feedback budget. Independent blinded judgments favor EvalOpt-guided over Seed-guided outputs at tie-aware preference rates of 60.8% for critique-guided refinement and 59.1% for reward-guided training.
