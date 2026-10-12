---
title: "FORTE: A Production Framework for Feature Evaluation and Deprecation in Industrial Recommender Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13806"
tags: ["FORTE", "特征下线", "推荐系统"]
---

# FORTE: A Production Framework for Feature Evaluation and Deprecation in Industrial Recommender Systems

提出生产级特征评估与下线框架FORTE，搜索相关性模型下线43.3%特征，排序模型参数减少29.9%。

[阅读原文](https://arxiv.org/abs/2610.13806)

## 内容

arXiv:2610.13806v1 Announce Type: cross
Abstract: Production recommender systems have feature-lifecycle asymmetry: adding new features must produce gains on some metric, while feature removal must not regress any metric. In practice, feature deprecation is hard to prioritize as a feature can fail to be removed if it interacts with other features, its importance changes daily, it cannot be evaluated before production models change or data drift occurs, it is in contention for A/B test space with other launches, it causes regressions in an online A/B test, or it is consumed by multiple models that need to coordinate its deprecation. We present FORTE, a model-agnostic production framework for discovering, validating, and removing features. Its efficient perturbation implementation allows daily feature evaluation. To account for interactions, it evaluates candidate feature sets constructed from all the low-rank features through grouped ablation and its offline results are sufficiently predictive of online A/B tests to allow deprecations to proceed to online testing with confidence. Lineage tracing identifies all downstream consumer models to realize the full savings of removing a feature from the training set. We validate FORTE over 2 large-scale recommender systems and find that it identifies deprecable feature sets which do not cause online regressions, while the impact on efficiency depends on model characteristics. On a search-relevance model, FORTE resulted in 3 nested candidate sets of 32, 48, and 59 features. Online guardrails rejected the largest treatment. The 48-feature set was selected for deprecation, removing 43.3% of the model's features. On a large ranking model, FORTE identified 8 candidates for removal. Retraining and A/B testing confirmed no regression. Its launch reduced the trainable parameters by 29.9%, improved serving throughput by 19.8-25.5%, and reduced annual training costs by hundreds of thousands of dollars.
