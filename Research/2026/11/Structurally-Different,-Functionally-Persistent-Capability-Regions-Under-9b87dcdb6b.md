---
title: "Structurally Different, Functionally Persistent: Capability Regions Under Model Optimization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27445"
tags: ["能力区域", "量化剪枝", "参数重叠"]
---

# Structurally Different, Functionally Persistent: Capability Regions Under Model Optimization

优化后能力区域参数重组，但消融原区域仍可致编码能力基本消失。

[阅读原文](https://arxiv.org/abs/2611.27445)

## 内容

arXiv:2611.27445v1 Announce Type: new
Abstract: Large language model (LLM) capabilities have been associated with localized parameter regions, enabling targeted model editing and intervention. However, it remains unclear whether a region identified before model optimization remains an effective intervention target afterward. We evaluate the functional persistence and parameter overlap of coding capability regions across three instruction-tuned models under quantization, pruning, and LoRA-based adaptation. Although re-extracted regions exhibit substantial parameter reorganization, ablating the original region after optimization eliminates or nearly eliminates coding performance in almost all conditions, while magnitude-matched controls preserve performance. Partition analysis further shows that the shared subset of the original and re-extracted regions accounts for most of the observed ablation effect in the majority of conditions. These results demonstrate that parameter overlap and functional persistence are distinct: capability regions can remain causally effective intervention targets even when their parameter realization changes substantially.
