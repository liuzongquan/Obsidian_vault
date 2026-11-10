---
title: "When Guessing is Rewarded: Rethinking Language Model Evaluation with Distributional Uncertainty Scoring"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.04302"
tags: ["不确定性评分", "评测指标", "过度自信"]
---

# When Guessing is Rewarded: Rethinking Language Model Evaluation with Distributional Uncertainty Scoring

论文提出考虑完整答案分布的评测指标，区分对错误答案的过度自信与以弃答表达的不确定性，六个模型中半数基准得分为负。

[阅读原文](https://arxiv.org/abs/2510.04302)

## 内容

arXiv:2510.04302v3 Announce Type: replace
Abstract: Standard language model evaluation assigns scores to single predicted answers, rewarding high-confidence responses regardless of how residual probability mass is distributed over alternative options. This creates a systematic pressure toward overconfident guessing: under accuracy-based schemes, a model maximises its expected score by always committing to an answer rather than abstaining, even when its uncertainty is high. While penalty-based approaches partially address this by raising the confidence threshold for strategic guessing, they still treat all sub-threshold responses identically, ignoring a fundamental distinction in how models can express uncertainty - for example between hedging toward incorrect answers versus hedging toward "I don't know" responses. This paper introduces a novel evaluation metric to solve this problem of not considering a model's entire probability distribution over answer choices. The metric naturally distinguishes between harmful overconfidence in wrong answers and uncertainty expressed through abstention, providing scores in an interpretable default range. Through theoretical analysis and illustrative examples, the metric is shown to offer a more nuanced and aligned evaluation paradigm that incentivises models to express genuine uncertainty rather than guessing. Adapting 12 existing evaluation benchmarks to the metric's variants and measuring performance on six language models shows that for half of the tested benchmarks scores are negative across all tested models, indicating significant tendencies towards hallucination.
