---
title: "Right Numbers, Wrong Questions: Evaluating LLMs on Underspecified Financial Queries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38631"
tags: ["金融问答", "欠指定查询", "框架坍缩"]
---

# Right Numbers, Wrong Questions: Evaluating LLMs on Underspecified Financial Queries

论文研究金融助手的框架坍缩问题，即忽略用户未说明的指标、产品变体与税务规则，仍给出看似有据的错误答案。

[阅读原文](https://arxiv.org/abs/2610.38631)

## 内容

arXiv:2610.38631v1 Announce Type: new
Abstract: Financial assistants answer questions that sound factual but depend on what the user leaves unsaid: what a data figure measures, which product variant is meant, and the investor's situation and the rules that apply. An assistant that ignores these can still answer with a real number from its data, one that answers a different question. We call this frame collapse. We study it in Indian mutual funds, where product variants and tax rules are formally defined, so the correct answer can be computed for every reading. One study tests each challenge. Given an ambiguously labelled figure, models used it, often under the user's label. Given every alternative labelled, they listed them all, but the layout decided which came first. Missing a fact about the investor, weaker agents assumed a default or an outdated tax rule; requiring the fact did not guarantee its use. Because such answers match their data, checks against the data pass them. An AI judge caught mislabelled figures only when told what each field means, and still passed answers that silently chose another reading. We show how these failures arise, not how often, and propose controls for financial assistants.
