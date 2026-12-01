---
title: "Model Internals Speak Volumes: J-Lens Loudness Predicts Decodability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38349"
tags: ["J-Lens", "探针可解码性", "激活分析"]
---

# Model Internals Speak Volumes: J-Lens Loudness Predicts Decodability

提出J-Lens loudness，无需标签预测LLM激活中信号的可解码性并定位层与token位置。

[阅读原文](https://arxiv.org/abs/2611.38349)

## 内容

arXiv:2611.38349v1 Announce Type: new
Abstract: When probing the activations of a Large Language Model (LLM), several design decisions arise. Besides the probe design itself, one must choose which layer(s) and token position(s) to probe. These choices are often made heuristically or through expensive sweeps over candidate layers and positions, and to our knowledge, no method yet predicts the decodability of a signal directly from the activations. We take a step in this direction by introducing J-Lens loudness, a new application of the Jacobian lens (J-Lens) that guides these choices without labels or probe training. We represent a signal of interest by a small subset of the model's vocabulary, and define J-Lens loudness as the log probability mass that the J-Lens assigns to this subset at a given activation. In the reasoning chains of two LLM agents navigating grid worlds, the balanced accuracy of next-action probes increases steadily with direction signal loudness, and the same holds for a probe whose labels come from the environment rather than from the model. Loud positions are more decodable than random ones at every layer, and the loudest layer lies on the plateau of highest decodability found by a full probe sweep. Taken together, we show that J-Lens loudness can be used as a criterion to find token positions, and a suitable layer, whose activations contain underlying computation relevant to a signal of interest. We note that this is a work in progress and describe the limitations of this preprint in the the Discussion section under Limitations.
