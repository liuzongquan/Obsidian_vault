---
title: "When Multi-LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37296"
tags: ["多模型共识", "债务契约", "共同误差"]
---

# When Multi-LLM Agreement Misses Shared Errors: Evidence from Debt Covenants in 10-K Filings

以债务契约抽取显示多模型一致可能掩盖共享规则导致的误差，约二十分之一四模型均判负的文件实际含阈值。

[阅读原文](https://arxiv.org/abs/2611.37296)

## 内容

arXiv:2611.37296v1 Announce Type: cross
Abstract: To what degree does the convergence of two different LLMs on the same output signal accuracy? Multi-LLM consensus is widely used to automate data annotation and extraction tasks. This usually rests on the silent assumption that the models are independent, meaning that their errors are orthogonal. On this premise, agreement is taken to certify accuracy, and only the absence of agreement calls for a deeper review, by a larger model or a person. In this paper I study this fundamental assumption and show that raw agreement can hide an error that a pipeline rule induces in every model. I test this on a debt covenant extraction pipeline I built for accounting research. Four open-weight models read the same selected text from a stratified sample of 15,600 SEC 10-K filings under the same rules. I change one rule they all share: whether extractions from debt exhibits count alongside the 10-K body. With exhibits counted, every model's covenant measure rises, and the measured growth in covenant threshold disclosure since the early 2000s shrinks by about two fifths. Yet disagreement among the models barely moves. Reading sampled filings in full with separate LLMs, I find that about one in twenty filings that all four models label negative still states a qualifying threshold. All 16 sampled misses trace to rules the models share, such as which text they read or which clauses the prompt asks for. A review process triggered only by disagreement would miss these shared omissions.
