---
title: "RelateGS: Reliable Semantic and Relational Evidence for 3D Scene Understanding with Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33868"
tags: ["RelateGS", "3D视觉定位", "高斯泼溅"]
---

# RelateGS: Reliable Semantic and Relational Evidence for 3D Scene Understanding with Gaussian Splatting

在语言感知3DGS中抑制不可靠语义观测并构建3D关系图定向补采证据，Sr3D+ Acc@0.25提升7.9点。

[阅读原文](https://arxiv.org/abs/2610.33868)

## 内容

arXiv:2610.33868v1 Announce Type: new
Abstract: Language-aware 3D Gaussian Splatting (3DGS) has advanced language-driven 3D scene understanding by incorporating semantic and relational cues into reconstructed scenes. However, relation-aware grounding depends not only on representing such information, but also on whether the underlying scene-side evidence is reliable and sufficient. Multi-view semantic aggregation can incorporate weak observations, while object relations can remain under-observed along the available camera trajectory, leading to ambiguous evidence for target disambiguation. We present RelateGS, a structured language-aware Gaussian representation that selectively refines semantic and relational evidence for 3D visual grounding. RelateGS suppresses unreliable observations during semantic feature uplifting and consolidates multi-view object observations into a persistent 3D graph. The graph further identifies under-observed object relations and guides targeted re-querying of informative existing frames to complement their evidence. Experiments on Sr3D+ and Nr3D demonstrate competitive 3D grounding performance, improving the previous best by 7.9 and 1.7 percentage points at Acc@0.25, respectively.
