---
title: "From Observation to Intervention: Distilling Self-Generated In-Context Demonstrations via Executable Causal Intervention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21149"
tags: ["ECI2D", "因果干预", "自生成ICL"]
---

# From Observation to Intervention: Distilling Self-Generated In-Context Demonstrations via Executable Causal Intervention

提出ECI2D将语言理由抽象为可执行程序并施加因果干预，仅保留具迁移不变性的示例，分布漂移下增益超7分。

[阅读原文](https://arxiv.org/abs/2610.21149)

## 内容

arXiv:2610.21149v1 Announce Type: new
Abstract: Self-generated In-Context Learning (ICL) enables LLMs to synthesize their own few-shot demonstrations, often outperforming manual prompts. However, existing methods filter demonstrations by observation, assuming a rationale is high-quality if it leads to the correct output. We show such filtering suffers from \textit{observational equivalence}, whereby both faithful causal rationales and spurious post-hoc rationales can yield same outputs and are statistically indistinguishable from observation alone. Inspired by independent causal mechanisms, we argue that faithful rationales imply \textit{transfer invariance}, in which causal rationales should remain effective across logically similar samples. We instantiate this criterion as \textbf{E}xecutable \textbf{C}ausal \textbf{I}ntervention for \textbf{D}emonstrations \textbf{D}istillation (ECI2D), which abstracts language rationales into executable programs and applies the causal interventions ($do$-operator) on logically similar samples, retaining only those demonstrations that imply transfer invariance. Experiments on math, logical and commonsense reasoning benchmarks demonstrate that ECI2D consistently outperforms observation-based ICL while retaining far fewer demonstrations, with gains exceeding 7 points as the test distribution shifts.
