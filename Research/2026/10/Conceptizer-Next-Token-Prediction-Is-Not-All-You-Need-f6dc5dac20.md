---
title: "Conceptizer: Next-Token Prediction Is Not All You Need"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33027"
tags: ["Conceptizer", "概念级奖励", "下一词预测"]
---

# Conceptizer: Next-Token Prediction Is Not All You Need

论文提出Conceptizer训练框架，在下一词预测之外用约9K概念词表提供语义级奖励，在1B-8B三族模型上降低概念位置困惑度并提升知识与情感任务表现。

[阅读原文](https://arxiv.org/abs/2610.33027)

## 内容

arXiv:2610.33027v1 Announce Type: new
Abstract: Next-token prediction (NTP) rewards only the token that occurs next, penalizing every alternative. But natural language often offers many ways to express the same meaning. We introduce Conceptizer, a training framework that extends next-token prediction with a reward for meaning. Conceptizer uses a fixed, model-agnostic vocabulary of ~9K concepts, built from contextual synonyms, as units of meaning alongside tokens as units of text. It maps each next-token distribution to a concept distribution and shares the reward for the target meaning across its possible wordings. This provides a concept-level training signal without adding model parameters. Applied to 3 model families at 1B-8B parameters, Conceptizer achieves the lowest held-out NTP perplexity at concept-target positions and assigns the highest probability to contextual synonyms, against all 3 baselines. It also improves downstream performance on knowledge and sentiment tasks while remaining comparable on commonsense. These results show that language models can be directly optimized to predict meaning, not just the next token.
