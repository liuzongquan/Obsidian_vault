---
title: "Gaze-Only Reading-Goal Classification via Knowledge Distillation From a Word-Aligned Teacher"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00679"
tags: ["注视序列", "阅读目标", "知识蒸馏"]
---

# Gaze-Only Reading-Goal Classification via Knowledge Distillation From a Word-Aligned Teacher

用词对齐教师蒸馏GRU，仅凭注视序列分类阅读目标，平衡准确率提升3.39点。

[阅读原文](https://arxiv.org/abs/2612.00679)

## 内容

arXiv:2612.00679v1 Announce Type: cross
Abstract: Reading interfaces could adapt to whether users read for comprehension or seek specific information. Recent work combines fixation-level gaze with contextual text, requiring fixation-to-word alignment and a language encoder at inference. We instead use a word-aligned teacher only during training to supervise a GRU that receives thechronological fixation sequence. On OneStop, with readers and articles both held out, distillation raises balanced accuracy by 3.39 percentage points over the same GRU trained with hard labels. The improvement remains positive under reader-clustered and crossed reader/article bootstrap analyses. Shuffling teacher targets within each class reduces the gain by 1.90 points but does not eliminate it. Adding contextual text to the word-level teacher yields no detectable student benefit. On one laptop CPU thread, median and 95th-percentile forward-pass latencies are 5.08 and 16.57 ms.
