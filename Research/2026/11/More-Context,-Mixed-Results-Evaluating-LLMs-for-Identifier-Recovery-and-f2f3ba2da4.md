---
title: "More Context, Mixed Results: Evaluating LLMs for Identifier Recovery and Code Deobfuscation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19043"
tags: ["代码去混淆", "标识符恢复", "Qwen/OLMo"]
---

# More Context, Mixed Results: Evaluating LLMs for Identifier Recovery and Code Deobfuscation

在51个Java项目、3种混淆器上评测4种传统方法与3个LLM，LLM检测F1达91.56%但精确恢复率最高仅32.93%。

[阅读原文](https://arxiv.org/abs/2611.19043)

## 内容

arXiv:2611.19043v1 Announce Type: cross
Abstract: Source code is often obfuscated through identifier renaming, incentivizing reverse engineers to develop techniques for recovering meaningful names. To assess how LLMs compare with these techniques, we evaluate 4 traditional baselines and 3 LLMs (Qwen, OLMo and DeepSeek) on identifier detection and semantic recovery across 51 recent Java projects, 3 obfuscators, and 6 context/retrieval settings. LLMs generally outperform traditional techniques on both tasks, but benefit from different forms of context and settings: agentic retrieval yields the strongest detection results, reaching 91.56% $F\_1$, while enclosing-class context generally improves semantic recovery at a higher token cost. Despite these gains, exact recovery peaks at 16.42% overall (under one-hop context) and 32.93% for field names (under repository retrieval), which are the easiest to recover. Class identifiers are the hardest to detect, with a mean detection $F\_1$ of 48.48% across models, settings and obfuscators. More context is not always beneficial: larger methods hinder semantic recovery. Beyond identifier renaming, our experiments show that control-flow obfuscation degrades both tasks more than string encryption. Our findings provide useful ad hoc insights for reverse engineers choosing models and context strategies to deobfuscate code snippets.
