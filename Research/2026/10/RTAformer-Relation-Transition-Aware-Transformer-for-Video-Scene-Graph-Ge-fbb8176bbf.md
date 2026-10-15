---
title: "RTAformer: Relation-Transition-Aware Transformer for Video Scene Graph Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20091"
tags: ["RTAformer", "视频场景图", "关系变化"]
---

# RTAformer: Relation-Transition-Aware Transformer for Video Scene Graph Generation

针对视频场景图中的关系语义惰性，提出单阶段RTAformer分别建模实体持续与关系变化，在Action Genome提升召回。

[阅读原文](https://arxiv.org/abs/2610.20091)

## 内容

arXiv:2610.20091v1 Announce Type: new
Abstract: Video scene graph generation (VidSGG) aims to capture objects and their evolving relationships in videos. This requires accounting for both the persistence of object identities and abrupt changes in relationships. Existing methods aggregate information across frames to exploit temporal context, but an emphasis on consistency can obscure these changes. As a result, a model may retain its previous prediction even after the underlying relation has changed. We refer to this failure mode as relational semantic inertia. To address this issue, we propose Relation-Transition-Aware Transformer (RTAformer), a one-stage framework that separately models entity persistence and relation changes. It injects calibrated differences between adjacent-frame relation queries to guide predicate updates, while cross-frame instance alignment during training helps reduce cross-frame representational drift. Experiments on Action Genome show improvements in recall and mean recall over existing methods, with ablation studies supporting the contributions of the proposed components and comparisons using matched backbones showing larger gains on relation-transition frames than on non-transition frames.
