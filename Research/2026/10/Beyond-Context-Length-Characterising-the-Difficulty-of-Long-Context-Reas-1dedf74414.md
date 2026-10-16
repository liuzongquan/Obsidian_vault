---
title: "Beyond Context Length: Characterising the Difficulty of Long-Context Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22067"
tags: ["LURCH", "长上下文推理", "证据分散"]
---

# Beyond Context Length: Characterising the Difficulty of Long-Context Reasoning

构建LURCH长上下文推理基准6550实例，量化证据范围、分散度与推理深度三属性，发现其与性能强负相关。

[阅读原文](https://arxiv.org/abs/2610.22067)

## 内容

arXiv:2610.22067v1 Announce Type: new
Abstract: Long-context language models support ever longer context windows, and evaluations typically treat context length as the main indicator of difficulty. However, context length alone cannot explain why models fail on long-context tasks that require reasoning over complex information. Contexts of equal length can pose very different challenges: a task may be solvable from a single local passage, or it may require integrating evidence distributed across the full context. We quantitatively characterise this difficulty through three properties: evidence scope, how much necessary information must be found; evidence dispersion, how widely that information is scattered within the context; and reasoning depth, how many dependent steps are needed to derive an answer from it. We construct LURCH, a multi-domain question-answering benchmark of 6,550 instances with supporting evidence and reasoning graphs, enabling all three properties to be quantified. Evaluations of proprietary and open-weight models show that: (1) at fixed context length, all our three properties are strongly negatively correlated with model performance; (2) as context length increases, performance degrades sharply on samples with dispersed evidence, whereas it remains relatively stable on samples with localised evidence; and (3) difficulty compounds across properties, as questions with moderately high values on all three are harder than those with an extreme value on just one. These findings establish evidence scope, dispersion and reasoning depth as measures of long-context reasoning difficulty that complement context length.
