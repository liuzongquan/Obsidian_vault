---
title: "Verified experience improves materials prediction with large language models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33195"
tags: ["MatRecall", "材料预测", "MatMemBench"]
---

# Verified experience improves materials prediction with large language models

构建MatMemBench并提出MatRecall，将已验证预测作为情景记忆，无需重训练即比无记忆模型中位性能提升62%。

[阅读原文](https://arxiv.org/abs/2611.33195)

## 内容

arXiv:2611.33195v1 Announce Type: cross
Abstract: Materials discovery is an iterative loop: experiments and calculations verify predictions, and each outcome can inform the next. Yet most predictors are specialized single-task models fixed after training. Large language models have recently emerged as predictors across heterogeneous tasks but generally underperform specialized models, and retrieval-augmented variants discard their own outcomes. Benchmarks also score queries in isolation, leaving improvement from outcomes untested. Here we construct MatMemBench, a sequential benchmark of 22 materials tasks that reveals outcomes only after prediction and tests online adaptation, memory retention and cross-task transfer. We present MatRecall, a framework that lets large language models store verified predictions, with evidence, outcome and error, as episodes and recall them without retraining. MatRecall improved median performance by 62% over a memory-free model, exceeded specialized models on 11 tasks, remained useful after feedback stopped and transferred between related tasks. Verified experience could become a reusable resource for self-improving discovery loops.
