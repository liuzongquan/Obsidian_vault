---
title: "Global Security Blind Spots: Translation as a Safety Bypass in Low-Resource Languages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27304"
tags: ["翻译绕过", "低资源语言", "安全对齐"]
---

# Global Security Blind Spots: Translation as a Safety Bypass in Low-Resource Languages

在79种语言上测试十款模型，英语安全条件下翻译绕过率达21.9%至44.4%，风险集中于部分语系。

[阅读原文](https://arxiv.org/abs/2610.27304)

## 内容

arXiv:2610.27304v1 Announce Type: cross
Abstract: Large language models are deployed globally, yet safety alignment and evaluation remain concentrated in English: harmful requests refused in English can elicit unsafe completions when translated into low-resource languages. We evaluate ten widely deployed LLMs across 79 languages (English plus 78 low-resource) under a translation-bypass threat model, using a metric conditioned on English safety, which separates translation bypass from unsafety already present in English. English safety does not transfer reliably: conditioned on safe English completions, mean bypass rates range from 21.9% to 44.4%. Bypass risk concentrates in a subset of language families, a pattern broadly shared across models. The shared ordering is confounded with translation degeneracy, but its variation across models is significant and survives every control we apply. We also show that per-model bypass rates do not identify a stable ranking: nine of ten models change rank across three conditioning schemes that estimate the same quantity, with no change to any underlying response.
