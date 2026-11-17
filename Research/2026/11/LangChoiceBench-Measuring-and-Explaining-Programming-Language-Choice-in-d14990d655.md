---
title: "LangChoiceBench: Measuring and Explaining Programming-Language Choice in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.06041"
tags: ["LangChoiceBench", "Python偏好", "代码生成"]
---

# LangChoiceBench: Measuring and Explaining Programming-Language Choice in LLMs

提出LangChoiceBench项目级基准，评测25个LLM发现Python被过度选择，且存在"幻觉证据"式偏袒。

[阅读原文](https://arxiv.org/abs/2608.06041)

## 内容

arXiv:2608.06041v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) have been shown to exhibit strong Python preferences when generating project-level code, but there is currently no systematic way to measure this behaviour across new models. To bridge this gap, we introduce LangChoiceBench, a project-level code-generation benchmark for measuring Python preference, recommendation-implementation consistency, and language diversity. LangChoiceBench covers 28 projects across seven software areas where Python is often a poor default. We evaluate 25 diverse LLMs and find that Python remains heavily over-selected, recommendation-implementation consistency is low, and smaller open-weight models generally show stronger Python preference and lower language diversity. We further analyse 9,826 reasoning traces and find that most Python choices are automatic or driven primarily by ease, rather than explicit consideration of project requirements. In a smaller but important set of cases, models fabricate contextual support for choosing Python - a failure mode we call phantom evidence - or produce code that contradicts the language selected in their own reasoning.
