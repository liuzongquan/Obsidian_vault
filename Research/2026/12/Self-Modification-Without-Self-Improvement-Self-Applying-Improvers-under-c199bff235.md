---
title: "Self-Modification Without Self-Improvement? Self-Applying Improvers under Matched Budgets in LLM-Driven Algorithm Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04773"
tags: ["自我修改", "LLM算法设计", "IOHprofiler"]
---

# Self-Modification Without Self-Improvement? Self-Applying Improvers under Matched Budgets in LLM-Driven Algorithm Design

在等算力预算下比较自我改写与固定驱动器的改进器，发现在预设等价边界内自我修改并不必然带来自我提升。

[阅读原文](https://arxiv.org/abs/2612.04773)

## 内容

arXiv:2612.04773v1 Announce Type: cross
Abstract: In LLM algorithm design, the "improver" can rewrite itself. Can applying it to itself create a better improver than a fixed "driver" with the same resources? Four IOHprofiler experiments on six pseudo-Boolean problems compared self-application (R) with the "stateful fixed driver" (F) based on the frozen seed improver. Lineages had equal nested-call caps; the prespecified equivalence margin was $\delta = 0.05$. R rewrote itself; median improver size grew from 24 to 127 lines. Across 30 blocks at generation 5, $\Delta = +0.003$ (90% CI $[-0.027, +0.032]$), meeting equivalence. F gained $+0.044$ over the seed, below $\delta$, so equivalence cannot exclude R advantages below $\delta$. Continuation of the same blocks to generation 10 yielded similar results with nominal CIs; exploratory retests pointed to possible evaluation noise. Under a higher resource cap, $\Delta = -0.019$ (90% CI $[-0.036, -0.002]$), within equivalence bounds $\pm\delta$. With a different, weaker seed, R underperformed F ($\Delta = -0.055$; 95% CI $[-0.107, -0.003]$), but both outperformed that seed. The deficit arose mainly on three problems and was smaller in the original batch than in the "blind completion run". Self-modification need not imply self-improvement; comparisons with a fixed driver under shared resource limits distinguish them. Results apply only to one model's "non-thinking mode" and these problems.
