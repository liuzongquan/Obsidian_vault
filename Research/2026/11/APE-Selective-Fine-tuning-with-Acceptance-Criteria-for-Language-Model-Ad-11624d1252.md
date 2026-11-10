---
title: "APE: Selective Fine-tuning with Acceptance Criteria for Language Model Adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.19912"
tags: ["APE", "选择性微调", "BLEU"]
---

# APE: Selective Fine-tuning with Acceptance Criteria for Language Model Adaptation

APE通过小数据子集评估多候选参数更新并仅接受超阈值者，新闻摘要BLEU提升33.9%。

[阅读原文](https://arxiv.org/abs/2505.19912)

## 内容

arXiv:2505.19912v4 Announce Type: replace-cross
Abstract: We present Adjacent Possible Exploration (APE), a selective fine-tuning method for adapting large language models that systematically explores parameter modifications while maintaining model stability. Inspired by evolutionary optimization principles, APE evaluates multiple candidate parameter updates through fine-tuning on small data subsets and accepts only those exceeding a performance threshold. Unlike standard fine-tuning that follows single gradient directions, APE implements a filtered selection process that prevents destabilizing parameter changes while enabling systematic improvement. Our method achieves 33.9\% BLEU improvement and 36.2\% perplexity reduction on news summarization tasks while using minimal computational resources. The approach provides a practical framework for controlled model adaptation that balances performance gains with representational stability.
