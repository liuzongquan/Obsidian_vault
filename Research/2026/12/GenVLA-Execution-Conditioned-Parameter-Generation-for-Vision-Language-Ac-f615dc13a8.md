---
title: "GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39395"
tags: ["GenVLA", "VLA策略", "参数生成"]
---

# GenVLA: Execution-Conditioned Parameter Generation for Vision-Language-Action Policies

提出GenVLA，按视觉语言特征与执行历史动态生成VLA低秩参数，在LIBERO上以rank-4更新达93.0%平均成功率。

[阅读原文](https://arxiv.org/abs/2611.39395)

## 内容

arXiv:2611.39395v1 Announce Type: cross
Abstract: Pretrained Vision-Language-Action (VLA) models provide a powerful foundation for robot manipulation, yet adapting them to heterogeneous control demands remains challenging. Such heterogeneity arises not only across tasks but also within individual executions, where manipulation transitions through approach, grasping, transport, and placement, each requiring distinct control behaviors. Conventional low-rank adaptation (LoRA) relies on static parameter updates, while temporally adaptive variants remain constrained by predefined conditioning structures. We introduce GenVLA, an execution-conditioned parameter generation framework that dynamically synthesizes low-rank updates for a VLA's vision-language backbone and action expert from current visual-language features and short-term execution history. By generating distinct updates throughout closed-loop execution, GenVLA constructs an expressive parameter family from individually low-rank adaptations. Importantly, these generated updates exhibit structured variations associated with evolving manipulation stages, without requiring explicit phase supervision or online optimization. Experiments on LIBERO, RoboTwin 2.0, and real-world manipulation demonstrate strong performance, achieving 93.0% average success rate on LIBERO with rank-4 updates. Further ablations and parameter-space analyses validate the benefits of dynamic generation and reveal execution-dependent adaptation patterns. Code will be available soon.
