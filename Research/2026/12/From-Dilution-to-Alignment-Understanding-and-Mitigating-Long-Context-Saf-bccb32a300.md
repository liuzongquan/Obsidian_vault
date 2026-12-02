---
title: "From Dilution to Alignment: Understanding and Mitigating Long-Context Safety Degradation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01078"
tags: ["SALSA", "长上下文安全", "自蒸馏"]
---

# From Dilution to Alignment: Understanding and Mitigating Long-Context Safety Degradation

提出SALSA，用安全感知GSPO与分段自蒸馏缓解长上下文安全退化，使长短上下文安全率接近。

[阅读原文](https://arxiv.org/abs/2612.01078)

## 内容

arXiv:2612.01078v1 Announce Type: new
Abstract: As large language models (LLMs) become more capable, their safety risks become increasingly consequential. Existing safety research has focused primarily on short-context settings, leaving long-context safety alignment largely underexplored. Prior studies show that model safety degrades markedly as inputs grow longer, even when the surrounding context is entirely benign. We use safety-vector projection to trace this degradation through the attention and MLP pathways. Our analysis identifies two coupled mechanisms: input-side risk dilution, which reduces attention to risky queries, and downstream safety-perception decline in MLP layers. Guided by these findings, we propose SALSA (Safety-Aware Long-context Self-distillation Alignment). Its first component, Safety-Aware Group Sequence Policy Optimization (SA-GSPO), strengthens safety perception through response-level safety judgment. Its second component, Segment Summary On-Policy Self-Distillation (SS-OPSD), re-encodes diluted risk in segment summaries generated within reasoning and distills this behavior into a prompt-free policy. An exponential moving average (EMA) anchor on benign samples helps preserve response rates and general capabilities. Extensive experiments show that SALSA substantially improves long-context safety over Plain GSPO baselines and mitigates length-induced safety degradation, bringing long- and short-context safety rates into close agreement. General capability and response rates remain largely unaffected in both long- and short-context settings. Further mechanistic analysis also confirms that SALSA alleviates the attention- and MLP-level failures underlying long-context safety degradation.
