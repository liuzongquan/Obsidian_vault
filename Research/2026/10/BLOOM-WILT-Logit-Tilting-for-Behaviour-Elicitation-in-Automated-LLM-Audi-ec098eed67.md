---
title: "BLOOM-WILT: Logit Tilting for Behaviour Elicitation in Automated LLM Auditing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.31105"
tags: ["BLOOM-WILT", "LLM审计", "Logit倾斜"]
---

# BLOOM-WILT: Logit Tilting for Behaviour Elicitation in Automated LLM Auditing

提出BLOOM-WILT审计管线，通过多轮策略修订与logit混合诱导稀有行为，32个设置中30个优于基线。

[阅读原文](https://arxiv.org/abs/2608.31105)

## 内容

arXiv:2608.31105v2 Announce Type: replace
Abstract: Users of a deployed language model routinely encounter behaviours that have never been observed during testing, since deployment puts the model through orders of magnitude more interactions than any evaluation can simulate. Automated auditors can mitigate this issue as they are flexible enough to discover almost any specified behaviour, yet their random sampling approach makes them inefficient. To address this shortcoming, we introduce BLOOM-WILT, a full auditing pipeline that elicits natural multi-turn instances of rare behaviours, without training cost or access beyond the target's next-token distribution. On the user input side, WILT revises its conversational strategy across rounds, learning from previous scored interactions. On the model output side, WILT generates behaviour-relevant continuations by feeding the model with an elicitation prompt and mixing its next-token distribution with the unprompted model. We evaluate WILT across 4 target models and 8 behaviours, and show that it improves over the baseline in 30 of the 32 settings, thus revealing that a larger number of models exhibit harmful behaviours than previously suggested. Furthermore, WILT is the only method that can raise the mean presence of self-harm encouragement from 51% to 100% in Qwen3.5-4B, without decreasing the output probability of the generated text. Our code is available at https://github.com/AdrSkapars/bloom-wilt.
