---
title: "One Change at a Time: Compositional Text-to-Image Generation via Counterfactual Interventions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01172"
tags: ["OCAT", "组合生成", "反事实干预"]
---

# One Change at a Time: Compositional Text-to-Image Generation via Counterfactual Interventions

提出OCAT，将组合式文生图学习表述为场景不变的单因子反事实干预，并用3D仿真流程构建OCAT-Instruct-24K数据集。

[阅读原文](https://arxiv.org/abs/2612.01172)

## 内容

arXiv:2612.01172v1 Announce Type: new
Abstract: Modern flow matching models achieve remarkable visual fidelity in text-to-image (T2I) generation, yet compositional generation remains a persistent challenge. Comparative supervision has recently emerged as a promising direction, contrasting images across alternative captions or visual variants to enforce faithful factor binding. However, existing comparative supervision often remains confounded, as paired variants typically entangle target factors with unintended semantic or visual shifts. To bridge the gap, we propose OCAT, framing compositional learning as single-factor counterfactual interventions under invariant scene contexts. To curate such controlled interventions at scale, we build a 3D simulation pipeline with agent-guided repair, producing OCAT-Instruct-24K with isolated factor variations across canonical composition types. To exploit such variations, we design a counterfactual assignment objective for flow matching that discriminates target factors while maintaining flow regression and generation fidelity. Results on GenEval and T2I-CompBench++ across SD3.5 Medium and FLUX.1-Dev demonstrate consistent compositional gains, notably in spatial relations and attribute binding. Collectively, our findings highlight the value of scene context invariance, demonstrating the promise of controlled counterfactual supervision for T2I generation.
