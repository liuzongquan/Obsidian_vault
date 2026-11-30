---
title: "Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36832"
tags: ["令牌引导", "拒绝方向", "提示注入"]
---

# Token Tells: Prompt Tokens That Copy a Steering Vector Need Its Direction

研究少量提示令牌可模仿引导向量的效果，并提出移除方向的重评分测试。

[阅读原文](https://arxiv.org/abs/2611.36832)

## 内容

arXiv:2611.36832v1 Announce Type: cross
Abstract: We introduce token steering, a search for a few prompt tokens (a slot) that make an unmodified language model behave like a modified one, and a route test, which removes the modification's direction from the model and rescores the slot. On gemma-2b-it, Llama-3-8B-Instruct and Yi-6B-Chat, three searched tokens make the model refuse harmless requests, and removing the refusal direction takes all $62$ slots we judged to $0.004$ or less on a harm-grounded judge, while removing a random direction does not. Plain instructions depend on the direction only partly: on Llama-3-8B-Instruct, instructions that state a harm reason keep most of their harm-grounded refusal without it. Slots that imitate a Spanish SAE feature, a Spanish steering vector, function vectors, a French backdoor and an evil persona vector also need their direction, and for all but the persona plain instructions need it too. Refusal moves between models through text alone: slots searched against a steered model's saved replies teach it across model families, and slots pasted unchanged into other models, one of them ten times larger, act through the receiving model's own refusal direction and, where they transfer, give more harm-grounded refusal than a plain instruction to refuse. Given examples of a backdoor firing, the word that independent searches share is a true trigger word for eight of twelve backdoors, and searching against refusal metrics shows what they miscount: a harm-grounded judge reads $0.806$ on declines of material that a slot injects, where hand labels give $0.442$.
