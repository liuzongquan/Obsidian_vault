---
title: "When Citations Mislead? A Claim-Level Benchmark for Legal Hallucination Detection"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10971"
tags: ["PARCEL", "法律幻觉", "基准测试"]
---

# When Citations Mislead? A Claim-Level Benchmark for Legal Hallucination Detection

发布PARCEL法律主张级幻觉检测基准，含3396条纽约上诉法院引用主张，最强模型准确率达0.97。

[阅读原文](https://arxiv.org/abs/2610.10971)

## 内容

arXiv:2610.10971v1 Announce Type: cross
Abstract: Large language models are increasingly used in legal research and drafting, but they can still produce claims that sound convincing without being supported by the cited source. We introduce PARCEL, a benchmark for checking whether a legal claim is supported by the underlying authority. Using recent New York State Court of Appeals decisions, we build a dataset of 3,396 parenthetical-style claims labeled as Supported, Refuted, or Not Found. We cast this task as a three-way natural language inference problem and evaluate several state-of-the-art LLMs in a zero-shot setting. Although the strongest models reach up to 0.97 accuracy, the results also show an important weakness: models still incorrectly mark unsupported claims as supported, even when the full opinion text is provided. Across models, missing support is harder to detect than direct contradiction, and fabricated but plausible citations cause the largest drop in performance. Overall, PARCEL provides a practical benchmark for testing claim-level groundedness in legal RAG systems.
