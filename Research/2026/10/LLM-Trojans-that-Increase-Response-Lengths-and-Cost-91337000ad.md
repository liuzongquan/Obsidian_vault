---
title: "LLM Trojans that Increase Response Lengths and Cost"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24784"
tags: ["数据投毒", "木马", "响应长度"]
---

# LLM Trojans that Increase Response Lengths and Cost

揭示一种数据投毒木马可在触发词出现时延长响应长度以抬高用户token成本，并提出相应防御。

[阅读原文](https://arxiv.org/abs/2610.24784)

## 内容

arXiv:2610.24784v1 Announce Type: cross
Abstract: Management of the token-based costs of using LLMs has emerged as a significant problem. Some frontier-model providers charge five times per response token than per prompt token, while others offer prefilling discounts for prompt tokens. In this paper, we devise a defense against a new data-poisoning attack that plants a Trojan which increases the length of the response (and hence the cost to the user) when its trigger is present in the prompt. In particular, we demonstrate how a subtle Trojan may trigger on semantically similar instructions of an instruction fine-tuned LLM.
