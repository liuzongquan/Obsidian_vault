---
title: "XDecideBench: Evaluating Typed Decision Models and Confidence Policies Across Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01370"
tags: ["XDecideBench", "类型化决策", "多语言校准"]
---

# XDecideBench: Evaluating Typed Decision Models and Confidence Policies Across Languages

提出覆盖122种语言的XDecideBench，发现类型化决策模型在十二语言套件上均优于Qwen基座，但英语拟合的置信阈值在其他语言误差更高。

[阅读原文](https://arxiv.org/abs/2611.01370)

## 内容

arXiv:2611.01370v2 Announce Type: replace
Abstract: Typed Decision Models such as Jev, Clef and pplx-decider return a probability for each answer an application provides. Applications use them in many languages, but are compared mostly in English. We introduce XDecideBench, a multilingual benchmark of nine suites in 122 languages. On our twelve-language suite, three open models fine-tuned for typed decisions beat their Qwen base models in every language. On new test data with local base models, their accuracy gain is larger in languages with less web text than in those with more. They fix a similar share of base-model errors in both, so the larger gain may reflect weaker base models. The best model on the twelve-language suite is best on only two other suites. The best English model on each suite, chosen in hindsight, is significantly beaten in about a quarter of suite and language combinations. On Belebele, Decision-1 is best in English but falls far behind Jev in Burmese. A confidence threshold fitted on English to allow 5% errors gives a higher error rate on XNLI, even in German and French. XDecideBench shows that results from one suite or from English are a poor guide to how a model and its threshold behave in other languages.
