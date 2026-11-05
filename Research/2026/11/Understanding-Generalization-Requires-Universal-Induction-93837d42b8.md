---
title: "Understanding Generalization Requires Universal Induction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.34458"
tags: ["Solomonoff归纳", "泛化理论", "算法信息论"]
---

# Understanding Generalization Requires Universal Induction

论证通用AI泛化需以相对化Solomonoff归纳为形式最优，算法信息论是解释泛化的基础。

[阅读原文](https://arxiv.org/abs/2609.34458)

## 内容

arXiv:2609.34458v2 Announce Type: replace-cross
Abstract: Classical statistical theory is insufficient to explain the successes of general-purpose AI models, because it depends on handcrafted inductive biases that it cannot justify. No Free Lunch (NFL) theorems force any learner that beats chance on some environments to underperform on others. We might hope that past experience informs which environments to expect, but NFL applies equally to meta-learning. Thus, any method that makes meaningful predictions necessarily begins with an inductive bias external to the data. Choosing to bias toward short programs yields Solomonoff induction (SI), whose performance is competitive against all computable learners - albeit up to "constants" that become large when comparing against specialized methods that exploit background information. We therefore relativize SI to an information vantage point, biasing toward short programs with access to all preexisting information. This reframes the inductive bias: instead of seeking some absolute notion of simplicity, we favour accessibility with respect to our vantage point. An algorithm can only outpredict the relativized SI to the extent that its code contains additional information about the data, and no algorithm can generate such information. While SI is incomputable and hence not a practical algorithm, it provides a formal optimum for inference in the limit of infinite compute, and there is evidence to suggest that frontier AI systems roughly approximate it. Thus, the only known answer to meta-NFL is rooted in algorithmic information theory, which we should expect to play a fundamental role in explaining the generalization behaviour of modern (and future) AI systems.
