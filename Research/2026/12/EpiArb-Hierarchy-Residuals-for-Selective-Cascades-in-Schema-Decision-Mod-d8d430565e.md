---
title: "EpiArb: Hierarchy Residuals for Selective Cascades in Schema Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39382"
tags: ["EpiArb", "级联路由", "层次残差"]
---

# EpiArb: Hierarchy Residuals for Selective Cascades in Schema Decision Models

提出EpiArb用层次残差作为级联升级信号，在20%升级预算下接近全CoT效果。

[阅读原文](https://arxiv.org/abs/2611.39382)

## 内容

arXiv:2611.39382v1 Announce Type: new
Abstract: Schema decision models score typed candidate answers in one forward pass, and cascades decide which inputs to escalate to a slower chain-of-thought (CoT) model using the readout's scalar confidence. Scalar confidence says \emph{whether} the readout is unsure, not \emph{where} the evidence points: when the readout's option pooling and lexical prior wash out a short decisive span, the upstream evidence-routing heads often still prefer the right option. We introduce \textbf{EpiArb} (\emph{epistemic arbitration}), which measures this head--readout conflict as a \emph{hierarchy residual}, and argue that a cascade signal should be judged by how well it ranks inputs by \emph{escalate gain} (fast model wrong, CoT model right), not by how well it detects errors. By this yardstick the residual's magnitude carries information that confidence lacks, even where the heads do not know the answer; where they do, its direction additionally names a replacement answer and repairs the conflict locally at zero LLM cost. The residual ranks escalate gain better on every wash-out-prone suite we test, adding it to a learned deferral router lifts accuracy by $2.6$--$5.5$pp on the wash-out-prone public suites, and its ranking advantage, measured on validation before deployment, separates the public suites where it helps from those where Margin suffices. Under a matched $20\%$ escalate budget to a $35$B CoT model, the residual cascade, with local repair enabled only where validation shows it is safe, reaches $98.3\%$ on two independently seeded multi-field probes, within $0.5$pp of full CoT at one fifth of the calls, and beats logit-margin routing by $+2.5$pp pooled ($N{=}481$, exact McNemar $p{=}0.002$), where routers trained on validation gain labels do no better than Margin.
