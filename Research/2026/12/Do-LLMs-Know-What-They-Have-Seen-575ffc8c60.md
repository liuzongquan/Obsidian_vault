---
title: "Do LLMs Know What They Have Seen?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00380"
tags: ["OLMo 2", "熟悉度判断", "事实召回"]
---

# Do LLMs Know What They Have Seen?

研究LLM对事实熟悉度判断，发现其难以预测训练文本中是否包含该事实。

[阅读原文](https://arxiv.org/abs/2612.00380)

## 内容

arXiv:2612.00380v1 Announce Type: cross
Abstract: When a language model says a claim sounds familiar, has it learned the fact? This matters whenever a system lets that judgment decide whether to trust an answer or look it up. At four stages of training, we asked OLMo 2 13B how familiar factual claims seemed. Its ratings poorly predicted whether a search of its pretraining text would find a passage stating the claim. A passage can mention two names without saying how they are related. We therefore continued pretraining two other models on fictional facts, varying how often we stated each fact while holding name mentions and co-occurrences fixed. Asked for just the answer, such as an author's name, Olmo 3.1 32B improved from 10% correct after zero statements to 86% after sixteen. Qwen3.8-27B improved from 18% to 72%. The models often repeated the name when asked about a different relation, such as who translated the book. Yet claims stated 256 times received similar familiarity ratings as claims we never stated. Shown four options first, both performed near chance. Asked to match their unaided answer to an option, they usually chose correctly. For these facts, a familiarity check would overlook answers the model could already give.
