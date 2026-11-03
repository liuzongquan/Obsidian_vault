---
title: "Prompt Less, Smile More: Semantic Engineering in Lieu of Prompt Engineering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2511.19427"
tags: ["SemTexts", "语义工程", "Jac"]
---

# Prompt Less, Smile More: Semantic Engineering in Lieu of Prompt Engineering

提出语义工程方法与SemTexts语言机制，七个AI应用中集成代码量较提示工程减少5.46倍，任务表现相当或更好。

[阅读原文](https://arxiv.org/abs/2511.19427)

## 内容

arXiv:2511.19427v2 Announce Type: replace-cross
Abstract: AI-integrated applications increasingly rely on large language models (LLMs), but their intended behavior is not always fully specified by code. Meaning Typed Programming (MTP) automates prompt construction from program structure, yet selection criteria, output requirements, and application policies can remain unstated. We introduce Semantic Engineering, a methodology for identifying such missing intent and selectively adding and refining model guidance. We realize this methodology through Semantic Context Annotations (SemTexts), a dedicated language mechanism independent of documentation and schema metadata. SemTexts associate natural-language instructions with individual program entities and use declaration scopes to determine where they apply. Our implementation extends the Jac compiler and MTP runtime to preserve these associations and select applicable guidance during automatic prompt construction. We evaluate Semantic Engineering on seven AI-integrated applications and two standard benchmarks across three models. Across the applications, it achieves a 5.46-fold reduction in integration lines of code relative to Prompt Engineering while delivering equal or better task performance in most model-application settings, reaching up to 1.83 times the task performance of Prompt Engineering.
