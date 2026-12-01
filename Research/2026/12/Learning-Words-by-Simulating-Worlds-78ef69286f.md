---
title: "Learning Words by Simulating Worlds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39373"
tags: ["结果动词", "世界模拟", "视觉转移"]
---

# Learning Words by Simulating Worlds

用语言与视觉状态转移交错的序列训练自回归模型，发现视觉转移模拟集中提升结果动词习得。

[阅读原文](https://arxiv.org/abs/2611.39373)

## 内容

arXiv:2611.39373v1 Announce Type: new
Abstract: Result verbs such as open, slice, and fill describe not only what is present in a scene, but how an action transforms one world state into another. We study whether this causal structure provides a privileged learning signal for language models. We train an autoregressive model on interleaved language and visual transition sequences, where each example contains a triple of a pre-condition image, an action description, and a post-condition image. The model is trained with complementary objectives: inferring the action from an observed pre/post transition, predicting the post-condition from the pre-condition and action, and reconstructing the pre-condition from the post-condition and action. Across controlled ablations, visual transition simulation improves grounded word acquisition when it is paired with sufficient language supervision. The gains are concentrated on verbs rather than nouns, and within verbs, on result verbs rather than manner verbs, consistent with the fact that result verbs are defined by observable state changes while manner verbs depend more on motion trajectories. These findings suggest that grounding verb semantics requires more than aligning words with percepts: it requires predictive models of how the world changes.
