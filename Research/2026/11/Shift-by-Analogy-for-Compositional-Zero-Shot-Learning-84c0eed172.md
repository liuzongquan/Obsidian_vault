---
title: "Shift by Analogy for Compositional Zero-Shot Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30342"
tags: ["SBA", "组合零样本", "属性-物体"]
---

# Shift by Analogy for Compositional Zero-Shot Learning

提出Shift by Analogy，通过加减残差迁移属性变化，提升组合零样本识别在多个基准的表现。

[阅读原文](https://arxiv.org/abs/2611.30342)

## 内容

arXiv:2611.30342v1 Announce Type: new
Abstract: Compositional zero-shot learning recognizes attribute-object pairs absent from training. An unseen pair has a semantic description but lacks an observed visual reference. We propose Shift by Analogy (SBA) to make unseen compositions visually seen through a shift-then-match process. Its core add-subtract-add rule transfers an attribute change between two seen image-text residuals on a source object to a reference residual on the target object. This shifts the target's own text feature toward its visual center; learned refinement produces a proxy for matching query images. During training, each target is excluded from its supports, and recognition is learned using references constructed from other pairs. An analogy library and same-object attention extend this construction across candidates, while joint learning integrates proxy matching with semantic and primitive evidence. Visual-center analysis confirms substantially improved correspondence for unseen compositions. Experiments across three standard benchmarks show that SBA consistently outperforms strong CZSL baselines under both closed- and open-world evaluation.
