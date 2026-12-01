---
title: "Selective Capability Removal in Open-Weight Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38283"
tags: ["能力移除", "开源权重", "遗忘学习"]
---

# Selective Capability Removal in Open-Weight Models

测试现有事后遗忘与参数定位方法，均无法选择性移除能力、抵御微调与消融攻击并保留邻近技能。

[阅读原文](https://arxiv.org/abs/2611.38283)

## 内容

arXiv:2611.38283v1 Announce Type: cross
Abstract: We tested whether existing post-hoc unlearning and parameter-localization methods can selectively remove a capability from an open-weight model, withstand fine-tuning and abliteration attacks, and leave neighboring skills intact. Across benign-proxy experiments on factual recall and code execution in public models (67M to 8B parameters), none of them did. Four failure modes recurred. First, models that refused direct questions or lost completion-ranking accuracy still identified true answers under candidate-ranking or Yes/No queries. Second, broad multi-layer edits on Perl programming hit sharp execution cliffs that prevented reliable early stopping, while gradual single-layer edits recovered at least half of their lost performance from 8 fine-tuning examples. Third, casting fp32 training states to bf16 erased gentle unlearning and recovery updates alike, so training-precision reads and weight diffs misrepresented deployed behavior. Fourth, four weight- and feature-localization methods (VPD, tPD, PISCES, and entity-token embedding resets) failed to beat untargeted baselines or stayed inconclusive against random-site controls. Post-hoc unlearning cannot carry an open-weight safety case on its own today.
