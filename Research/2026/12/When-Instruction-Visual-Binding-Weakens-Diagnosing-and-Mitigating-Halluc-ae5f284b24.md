---
title: "When Instruction-Visual Binding Weakens: Diagnosing and Mitigating Hallucinations in Large Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39304"
tags: ["ReBind", "LVLM幻觉", "指令视觉绑定"]
---

# When Instruction-Visual Binding Weakens: Diagnosing and Mitigating Hallucinations in Large Vision-Language Models

提出IVBS诊断指标，发现指令视觉绑定下降伴随LVLM幻觉，并提出无需训练的ReBind框架在多个基准缓解幻觉。

[阅读原文](https://arxiv.org/abs/2611.39304)

## 内容

arXiv:2611.39304v1 Announce Type: cross
Abstract: Large vision-language models (LVLMs) have demonstrated remarkable performance on multimodal tasks, yet hallucinations continue to severely limit their reliability. Existing gradient-based methods evaluate the contributions of different token categories separately, overlooking their intrinsic relationships and how they evolve during generation. To bridge this gap, we introduce a novel hallucination diagnostic metric called the Instruction--Visual Binding Score (IVBS), which quantifies the visual sensitivity of the current query's dependence on the instruction. Based on the proposed IVBS, we reveal an insightful finding, i.e., IVBS declines typically coincide with hallucination generation, indicating weakened instruction--visual binding. Motivated by this observation, we propose ReBind, an effective and training-free inference framework with two sequential stages, to mitigate hallucinations. Specifically, we first design Instruction--Visual Semantic Enhancement (IVSE) to strengthen instruction--visual representations for reuse in subsequent generation during the prefill stage. Then, in the decoding stage, we introduce Binding-Guided Rethinking (BGR) to correct token choices at risk of hallucination. Furthermore, to provide visual evidence for subsequent predictions, we design a Prefill Memory Reinjection (PMR) method. Finally, extensive experiments and comparisons are conducted on multiple dominant benchmarks, e.g., POPE, CHAIR, MME, and AMBER. The comprehensive experimental results demonstrate that, compared with current works, our ReBind shows promising performance and can significantly mitigate hallucinations in LVLMs, which verifies the effectiveness of the proposed frameworks.
