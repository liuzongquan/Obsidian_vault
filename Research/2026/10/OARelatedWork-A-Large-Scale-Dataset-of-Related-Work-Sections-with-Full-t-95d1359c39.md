---
title: "OARelatedWork: A Large-Scale Dataset of Related Work Sections with Full-texts from Open Access Sources"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2405.01930"
tags: ["相关工作生成", "多文档摘要", "全文上下文"]
---

# OARelatedWork: A Large-Scale Dataset of Related Work Sections with Full-texts from Open Access Sources

发布OARelatedWork相关工作生成数据集，含94,450篇论文全文，GPT-4o-mini全文本条件下证据扎实率降至83.8%。

[阅读原文](https://arxiv.org/abs/2405.01930)

## 内容

arXiv:2405.01930v3 Announce Type: replace
Abstract: This paper introduces OARelatedWork: a dataset for related work generation from open-access sources. It is the first large-scale multi-document summarization dataset for related work generation, containing whole related work sections and full texts of cited papers. Its validation and test splits are constructed so that every source paper is available in full text, enabling controlled evaluation of full-text related work generation. The dataset includes 94 450 papers from multiple domains. With OARelatedWork, we aim to shift the field from generating parts of related work sections from abstracts only to generating entire related work sections from all available content. We (i) benchmark a wide spectrum of models, highlighting that synthesizing massive full-text contexts remains challenge for tested cost-effective Large Language Models (LLMs): under our statement-level judge, GPT-4o-mini's evidence-grounded True rate drops from 92.9% with abstracts to 83.8% with full texts. We (ii) empirically analyze human writing behavior through a human evaluation over 40 papers and 408 factual statements, revealing that authors frequently introduce abstractive claims ungrounded in localized source texts; consequently, tested LLMs actually surpass human baselines in strict, evidence-grounded factuality. Finally, we (iii) conduct a fine-grained meta-evaluation, revealing that standard reference-based metrics are inadequate for evaluating such long-form structured outputs, and introduce a robust statement-level evaluation framework to address this gap.
