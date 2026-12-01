---
title: "Generalizable Probes for Detecting Factual Correctness in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39659"
tags: ["激活探针", "幻觉检测", "四分类标注"]
---

# Generalizable Probes for Detecting Factual Correctness in LLMs

提出平衡四分类标注方案训练激活探针，跨数据集零样本检测LLM事实错误，6个OOD设置中5个优于二元探针。

[阅读原文](https://arxiv.org/abs/2611.39659)

## 内容

arXiv:2611.39659v1 Announce Type: new
Abstract: Language models are often reported to hallucinate factual information. Activation probes offer a lightweight way to detect them, yet probes trained on one benchmark often fail to generalize to others. In this work, we introduce a balanced four-class labelling scheme which improves cross-dataset performance. Across three instruction-tuned LLMs and three QA datasets with up to 6.2K test examples, non-linear probes trained solely on TriviaQA generalize zero-shot to HaluEval and PopQA, outperforming conventional binary end-of-sequence probes in five of six out-of-distribution settings. We also show that non-linear probes outperform linear baselines. We hope that our findings will enable more generally usable probes in detecting factual recall errors.
