---
title: "Beyond Public Access in LLM Pre-Training Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.00020"
tags: ["DE-COP", "预训练数据", "版权"]
---

# Beyond Public Access in LLM Pre-Training Data

用34本O'Reilly书籍和DE-COP检测，GPT-4o对非公开书籍识别AUROC为0.82，而GPT-3.5 Turbo与GPT-4o Mini接近随机。

[阅读原文](https://arxiv.org/abs/2505.00020)

## 内容

arXiv:2505.00020v3 Announce Type: replace-cross
Abstract: Using a legally obtained dataset of 34 copyrighted O'Reilly Media books (13,962 paragraphs), we apply the DE-COP membership inference attack to test whether OpenAI models show recognition of non-public (pay-walled) content they were not licensed to train on. Our main contribution is examining non-public books, which allows us to consider potential access violations and not just training inclusion. Our results suggest that GPT-4o, OpenAI's more recent and capable model in our sample, exhibits patterns consistent with recognition of non-public books, with an AUROC score of 0.82 (95% bootstrapped CI: 0.60-0.96) -- where above 50% is better than random chance. GPT-3.5 Turbo (trained two years prior) and the smaller GPT-4o Mini both score near chance recognition on non-public data (0.54 and 0.56, respectively). Results are robust to independent paraphrasers (Gemma and Qwen) and leave-one-book-out sensitivity analyses. We also test both GPT-4o and GPT-4o mini, with the same October 2023 training cutoff date, to ensure the model is not simply identifying language shifts over time. These findings support disclosure requirements for pre-training data provenance and formal licensing markets for training content. Results remain preliminary given the small book sample, possible contamination of post-cutoff controls, and differences across models in size, architecture, and training composition.
