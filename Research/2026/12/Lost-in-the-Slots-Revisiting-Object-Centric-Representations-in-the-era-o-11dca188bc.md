---
title: "Lost in the Slots: Revisiting Object-Centric Representations in the era of Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38775"
tags: ["物体中心表示", "槽位表示", "绑定问题"]
---

# Lost in the Slots: Revisiting Object-Centric Representations in the era of Foundation Models

系统评测发现槽位式物体中心表示在VQA、定位与幻觉基准上均劣于稠密patch特征。

[阅读原文](https://arxiv.org/abs/2611.38775)

## 内容

arXiv:2611.38775v1 Announce Type: cross
Abstract: Object-centric representation learning (OCL) has long been proposed as a principled solution to the binding problem, promising improved compositional reasoning and robustness. Yet its effectiveness in the era of foundation models remains unclear. We systematically evaluate whether explicit object-centric (OC) representations improve binding by pairing slot-based representations with pretrained foundation LLMs and evaluating them on diverse open-ended VQA, grounding, and hallucination benchmarks. Contrary to common assumptions, we find that slot-based OC representations consistently underperform dense patch-based features across all settings. To understand these failures, we analyze slot representations through the lens of the core components of binding: scene segregation and object representation, and identify three key limitations: (i) inferior scene segregation compared to the implicit grouping already present in pretrained visual backbones, (ii) inherent information loss introduced during slot encoding that degrades downstream reasoning, and (iii) weak attribute encoding of fine-grained object properties such as category, color, and spatial position. Extending our analysis beyond slot representations, we find that although dense visual representations exhibit stronger binding, they are themselves imperfect, with additional binding failures arising in the LLM. Overall, our findings challenge the practical utility of existing OCL methods in foundation models and suggest that future approaches should preserve rich visual information while introducing object-centric mechanisms that enable more reliable multimodal binding.
