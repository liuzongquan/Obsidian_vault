---
title: "Right Domain, Wrong Code: Benchmarking LLMs on Multilingual Hierarchical Code Assignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39164"
tags: ["ManifestoBench", "层级编码", "多语言"]
---

# Right Domain, Wrong Code: Benchmarking LLMs on Multilingual Hierarchical Code Assignment

发布ManifestoBench，用15万条人工编码准句评测LLM多语言层级政策编码，最强模型精确码准确率30.9%-48.4%。

[阅读原文](https://arxiv.org/abs/2611.39164)

## 内容

arXiv:2611.39164v1 Announce Type: new
Abstract: Can large language models reproduce the fine-grained distinctions of an established coding scheme? We introduce ManifestoBench, a multilingual benchmark derived from the Comparative Manifesto Project (CMP), with 150,000 code-stratified, human-coded quasi-sentences from 513 election manifestos in 48 countries, 32 document languages, and 56 codes nested in seven policy domains. We evaluate eight API models across four families. Four cost-efficient models achieve 21.1-34.3% exact-code accuracy and 38.4-57.0% domain accuracy. On a paired 30,000-instance subset, four stronger models achieve 30.9-48.4% exact-code accuracy and 53.1-65.4% domain accuracy. For the four cost-efficient models, predicting the domain before the code improves exact accuracy by 0.8-8.6 percentage points; supplying the gold domain and restricting the candidate set yields 50.2-55.4% exact accuracy. Reasoning gains vary by model. A training-screened ManifestoBERTa reference reaches 51.9% on a separate paired subset. Taken together, these results show that broad-domain recognition can mask substantial error in the final code. This distinction is especially consequential when the label space is fixed by an external institution: the model must reproduce the scheme as it stands. ManifestoBench therefore releases hierarchy-aware metrics, paired diagnostic conditions, prompts, and reproducible evaluation code.
