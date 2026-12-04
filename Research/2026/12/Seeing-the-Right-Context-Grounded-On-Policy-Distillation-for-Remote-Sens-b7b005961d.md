---
title: "Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34700"
tags: ["GeOPD", "遥感VQA", "在线蒸馏"]
---

# Seeing the Right Context: Grounded On-Policy Distillation for Remote Sensing

构建GeoContext-5K并提出来自教学区的在线蒸馏方法GeOPD，提升遥感场景理解VQA表现。

[阅读原文](https://arxiv.org/abs/2611.34700)

## 内容

arXiv:2611.34700v2 Announce Type: replace
Abstract: Remote sensing scene understanding requires multimodal large language models (MLLMs) to interpret queried targets in relation to nearby objects and surrounding structures, which serve as spatial references or define the scope of an answer. However, standard answers and bounding boxes often leave these contextual relationships implicit. Thus, we construct GeoContext-5K to make them explicit in 5,394 training pairs for visual question answering (VQA), with spatial cues, visual facts, and supporting regions. GeOPD uses these annotations for on-policy distillation, guiding a frozen teacher with region marks on the full image and a visual fact while preserving surrounding spatial references. It prioritizes teacher corrections that agree with the shift in the student's next token distribution when evidence is restored. A complementary objective weights the contrast between the student's scores on the two views by how much masking lowers the teacher's log probability for the same sampled token. Experiments on five remote sensing VQA benchmarks show that GeOPD outperforms the evaluated open-source MLLMs and matched post-training baselines, improving over the 4B and 9B base models by 5.81 and 2.97 percentage points on average. The dataset and code will be publicly released at https://github.com/YeeCharm/GeOPD.
