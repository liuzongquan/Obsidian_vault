---
title: "Large language models for post-publication peer review: Evidence from expert recommendations and citation indicators"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16387"
tags: ["同行评议", "LLM评测", "引用指标"]
---

# Large language models for post-publication peer review: Evidence from expert recommendations and citation indicators

评测LLM做发表后同行评议，推荐任务准确率超0.8，但细粒度评分仍低于0.5。

[阅读原文](https://arxiv.org/abs/2604.16387)

## 内容

arXiv:2604.16387v2 Announce Type: replace-cross
Abstract: Assessing scientific research quality is essential to scholarly communication, yet conventional approaches face limitations in scalability, subjectivity, and timeliness. This study examines whether large language models (LLMs) can support post-publication peer-review tasks by benchmarking against expert judgments and citation-based indicators. Using H1 Connect, a post-publication peer-review platform, we construct two tasks: article recommendation (Task 1, coarse-grained) and recommended article rating, classifications, and expert-style commenting (Task 2, fine-grained). Models include BERT variants (BERT, SciBERT, BioBERT, PubMedBERT, SentenceBERT, and RoBERTa), general-purpose LLMs (GPT-4o-mini, Llama 3.3-70B, Qwen3-235B, Gemini 2.5 Flash-Lite, and DeepSeek V3.1), and reasoning-oriented LLMs (GPT-o3-mini, GPT-5, and DeepSeek R1), are evaluated under zero-shot, few-shot, and supervised fine-tuning strategies. Accuracy-wise, the best-performing model in Task 1 achieves above 0.8 under supervised fine-tuning, with precision and recall exceeding 0.8 for both the recommended and not recommended classes, while Task 2 remains below 0.5. Few-shot generally provides modest improvements over zero-shot, while supervised training performs best. Model outputs show positive but moderate correlations with citation indicators, reaching 0.63 (rank-biserial) in Task 1 and 0.45 (Spearman) in Task 2. Overall, these findings suggest that current LLMs have the potential to assist coarse screening workflows but should not yet replace expert evaluation.
