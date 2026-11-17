---
title: "Teaching Language Models to Adapt Answer Granularity to Their Confidence"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21211"
tags: ["答案粒度", "置信度", "模型微调"]
---

# Teaching Language Models to Adapt Answer Granularity to Their Confidence

论文用采样一致性与多粒度识别做模型条件监督，使4个模型在低置信时更常给出更粗粒度答案。

[阅读原文](https://arxiv.org/abs/2611.21211)

## 内容

arXiv:2611.21211v1 Announce Type: new
Abstract: When precise details are uncertain, a coarser answer can retain useful information without guessing or abstaining. We investigate whether language models can learn this behavior through model-conditioned supervision derived from consistency across sampled responses and recognition of answers at different granularity levels. We evaluate LFM2.5-1.2B, Ministral~3~3B, Qwen3.5-9B, and Gemma~4~31B on temporal and geographic questions and three generalization datasets. In several in-domain settings, fine-tuning improves the balance of correctness and informativeness beyond coarsening base answers to the best fixed level. Across generalization datasets, all four models produce coarser answers more often at low than high base-model confidence. The three smaller models' answers are also preferred over base responses on held-out relations when correctness and granularity are considered jointly. These findings demonstrate learnable confidence-related granularity adaptation, with benefits varying by model.
