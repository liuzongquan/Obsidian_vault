---
title: "IntPro: Context-Aware Intent Inference via Selective Retrieval from User History"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.03325"
tags: ["意图推断", "历史检索", "IntPro"]
---

# IntPro: Context-Aware Intent Inference via Selective Retrieval from User History

提出IntPro代理智能体，学习直接推断或生成意图解释以选择性检索用户历史。

[阅读原文](https://arxiv.org/abs/2603.03325)

## 内容

arXiv:2603.03325v2 Announce Type: replace-cross
Abstract: Accurately understanding user intent in context is essential for large language models (LLMs) to provide effective assistance. However, observed behavior may support multiple plausible intents, making the current context alone insufficient for identifying the user's underlying goal. A user's interaction history may contain recurring context-to-intent patterns that help disambiguate the current intent. Leveraging such historical patterns requires deciding whether to invoke retrieval for the current context and, if so, forming queries that express plausible intents rather than relying on contextual similarity alone. We present IntPro, a proxy agent that learns to either infer intent directly from the current context or generate candidate intent explanations to retrieve intent-aligned records from the user's history. We design intent explanations as a shared intent-oriented natural-language form that expresses the observed action, its functional goal, and a cue-to-intent rationale. Label-conditioned explanations represent historical records, while candidate explanations generated from the current context serve as retrieval queries in the same form. IntPro first learns direct and retrieval-conditioned inference through Direct-and-Retrieval supervised fine-tuning (SFT). IntPro then uses multi-turn GRPO with a retrieval-decision reward to jointly optimize intent prediction and selective retrieval mechanism. Experiments across three scenarios and three model backbones demonstrate that IntPro consistently improves context-aware intent inference.
