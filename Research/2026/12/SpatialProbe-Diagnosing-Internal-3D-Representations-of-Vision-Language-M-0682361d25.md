---
title: "SpatialProbe: Diagnosing Internal 3D Representations of Vision-Language Models for Fine-Grained Spatial Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39740"
tags: ["SpatialProbe", "VLM空间推理", "3D表征"]
---

# SpatialProbe: Diagnosing Internal 3D Representations of Vision-Language Models for Fine-Grained Spatial Reasoning

提出表征级诊断框架SpatialProbe，发现VLM内部3D表征在越细粒度属性上越早失效。

[阅读原文](https://arxiv.org/abs/2611.39740)

## 内容

arXiv:2611.39740v1 Announce Type: cross
Abstract: Current vision-language models (VLMs) achieve strong spatial understanding of what they see, yet fall far behind humans in fine-grained spatial reasoning, which requires imagining beyond what is seen. Inspired by the cognitive reasoning chain in which humans mentally construct a 3D representation of the scene, operate on it, and reason from it for further action, we ask whether VLMs construct, operate on, and use internal 3D representations. Existing benchmarks score only the final outcome, while representation-level diagnostic studies mainly probe object positions in static scenes, leaving open whether these representations are operable at a fine granularity. To this end, we propose SpatialProbe, a representation-level diagnostic framework that follows this cognitive reasoning chain to probe a VLM's hidden states in three dimensions (construction, operation, and use) at increasing granularity from position to orientation and geometry. We further build SpatialProbe-Bench, which pairs a diagnostic set that directly evaluates a specific property for fine-grained spatial reasoning in the internal representations with a closed-loop planning set that requires the same reasoning property for success. Our experiments test and analyze a diverse set of VLMs. We find that the finer the 3D property, the earlier the internal 3D representations of VLMs break, both at an earlier step of this cognitive reasoning chain and at an earlier representation along inference from the input to the answer. These findings highlight the importance of operable internal 3D representations for fine-grained spatial reasoning.
