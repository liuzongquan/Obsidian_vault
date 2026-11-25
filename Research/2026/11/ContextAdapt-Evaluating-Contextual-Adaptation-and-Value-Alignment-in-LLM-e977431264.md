---
title: "ContextAdapt: Evaluating Contextual Adaptation and Value Alignment in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38260"
tags: ["ContextAdapt", "价值对齐", "专业情境"]
---

# ContextAdapt: Evaluating Contextual Adaptation and Value Alignment in LLMs

提出ContextAdapt框架，评测12个LLM在医学、法律、金融等专业情境下价值应用的适应性。

[阅读原文](https://arxiv.org/abs/2609.38260)

## 内容

arXiv:2609.38260v2 Announce Type: replace-cross
Abstract: Values such as honesty, autonomy, and confidentiality are often regarded as general principles underpinning AI alignment. However, what it means to act in accordance with these values can depend on the context in which a decision is made. In this paper, we ask whether large language models (LLMs) appropriately adapt the application of a value across professional settings, while remaining consistent when contextual changes do not alter the relevant professional norm. To study this, we introduce ContextAdapt, an evaluation framework covering honesty, autonomy, and confidentiality across medicine, law, finance, and national security. Drawing on primary-source professional and regulatory documents, we construct a value x domain framework and use this to develop scenarios testing both default professional rules and recognised exceptions. We evaluate 12 LLMs on both the actions they recommend and the justifications they provide. In our main experiment, models achieve 95.9% mean action-level appropriateness, although the use of the correct domain-specific justification varies substantially across models, from 25.6% to 76.9%. In a separate factorial experiment, explicitly naming the professional domain and changing the role of the model have limited effect on behaviour, whereas changing stakes produces a 10.3-point average difference between low- and high-stakes conditions and severe but localised failures. These results show that evaluating value alignment requires us to consider not only whether models follow abstract principles, but whether they apply them appropriately across different contexts.
