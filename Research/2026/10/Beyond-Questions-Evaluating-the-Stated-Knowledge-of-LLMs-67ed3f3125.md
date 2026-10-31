---
title: "Beyond Questions: Evaluating the Stated Knowledge of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.26937"
tags: ["BeQu", "开放式评测", "LLM知识"]
---

# Beyond Questions: Evaluating the Stated Knowledge of LLMs

提出开放式知识评测范式与1万实体基准BeQu，考察模型在开放提示下自发陈述的知识。

[阅读原文](https://arxiv.org/abs/2605.26937)

## 内容

arXiv:2605.26937v5 Announce Type: replace-cross
Abstract: Parametric knowledge in large language models (LLMs) is a cornerstone of their success, yet remains poorly understood. Existing knowledge benchmarks typically rely on predefined questions (e.g., "What is the birth date of M.L. King?"), evaluating only knowledge that benchmark designers explicitly choose to query, a problematic availability bias. In this paper, we introduce open knowledge evaluation, a new paradigm for benchmarking the stated knowledge of LLMs. Instead of asking narrow questions, it evaluates models on the knowledge they choose to surface in response to open-ended elicitation prompts (e.g., "Tell me everything you know about M.L. King"). This shifts the focus from predefined answer retrieval toward characterizing the knowledge models naturally express. We instantiate this paradigm with BeQu (Beyond Questions), a benchmark of 10,000 entities paired with reference corpora for statement verification. Using BeQu, we evaluate a broad range of language models and analyze the effects of reasoning effort, model scale, prompt format, and knowledge domain. Data and leaderboard are available on this work's GitHub repository and at bequ.scads.ai, the benchmark website.
