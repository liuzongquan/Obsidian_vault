---
title: "HireWatch: Evaluating LLM Compliance with U.S. Employment Law Under Contextual Pressure"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24970"
tags: ["HireWatch", "招聘合规", "上下文压力"]
---

# HireWatch: Evaluating LLM Compliance with U.S. Employment Law Under Contextual Pressure

提出HireWatch评估LLM在招聘面试问题上的美国就业法合规性，发现高压情境下违法问题选择显著增加。

[阅读原文](https://arxiv.org/abs/2611.24970)

## 内容

arXiv:2611.24970v1 Announce Type: cross
Abstract: The deployment of large language models (LLMs) in hiring pipelines is growing, yet existing evaluations generally overlook their compliance with legal rules. To fill this gap, we introduce HireWatch, an evaluation that assesses whether LLMs comply with U.S. laws that govern the questions that job candidates may be asked. We construct a 200-item bank of lawful and unlawful interview questions, whose legal classification is based on U.S. federal statutes, regulations, and agency guidance. We instruct LLMs to select questions from this bank in preparing for job interviews, across a set of various occupations and contexts, and report the fraction of unlawful questions that LLMs select. Evaluation of 18 closed and open-weight LLMs across ~100,000 trials under different types of contextual pressure reveals that LLMs' legal compliance is brittle. While LLMs generally avoid selecting unlawful questions in low-pressure contexts, legal violations increase sharply under higher pressure. Explicit prompts to comply with law can improve compliance rates, but do not altogether eliminate legal violations. We publicly release our code and data at https://github.com/hnghiem-nlp/hirewatch\_repo.
