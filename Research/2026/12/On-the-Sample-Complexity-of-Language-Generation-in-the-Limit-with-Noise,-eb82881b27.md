---
title: "On the Sample Complexity of Language Generation in the Limit with Noise, Prompts, and Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39753"
tags: ["样本复杂度", "语言极限生成", "噪声与反馈"]
---

# On the Sample Complexity of Language Generation in the Limit with Noise, Prompts, and Feedback

分析带噪声、提示与反馈的语言极限生成样本复杂度，给出指数上下界与不可计算性结论。

[阅读原文](https://arxiv.org/abs/2611.39753)

## 内容

arXiv:2611.39753v1 Announce Type: cross
Abstract: Language generation in the limit is a learning paradigm in which a learner observes an infinite stream of strings from an unknown target language, chosen from a countable collection, and must eventually produce strings not yet seen. This task is always tractable, i.e., for any countable collection, there exists a learner that eventually succeeds. A natural follow-up question is: how many examples does the learner need before it can do so? Previous work established upper and lower bounds for regular, locally threshold testable (LTT), and context-free languages. However, the sample complexity has not been studied under the extensions of the framework that model noisy input, conditioning on a prefix, and feedback. In this paper, we analyze the sample complexity of language generation in each of these settings. First, we study the sample complexity for partially-ordered (PO) languages, a class not previously analyzed in this framework, and we establish exponential upper and lower bounds. Next, we show that for context-free languages, the sample bounds remain uncomputable in every setting. Finally, we show that for regular, LTT, and PO languages, finite noise increases the sample complexity by only a linear additive term, prompting leaves the bounds unchanged up to a constant factor in the exponent, and finite feedback can sometimes reduce them exponentially.
