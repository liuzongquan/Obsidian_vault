---
title: "PRISM: Calibrating Black-Box Judges with Counterfactual Probes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18389"
tags: ["PRISM", "LLM裁判校准", "反事实探针"]
---

# PRISM: Calibrating Black-Box Judges with Counterfactual Probes

提出PRISM，用显式施加评价偏置时的分数变化作为代理雅可比并用岭回归学习修正，在SummEval与HANNA上提升与人类排序的一致性。

[阅读原文](https://arxiv.org/abs/2610.18389)

## 内容

arXiv:2610.18389v1 Announce Type: cross
Abstract: Large language models are increasingly used as judges to reduce reliance on costly human evaluation, yet their scores can systematically disagree with human judgments. We ask whether responses to an explicitly imposed evaluative bias can help correct a judge's implicit scoring biases. We introduce PRISM (Probe-based Residual Inference of Scoring Misalignment), which holds the evaluated content fixed and measures score changes when attributes are emphasized or de-emphasized. A local sensitivity model motivates representing these responses as a surrogate Jacobian. Ridge regression on human labels learns a correction to the baseline score. The resulting scoring protocol is rubric-free: it uses overall scores without requesting criterion-level ratings. In the main Jev and Sol comparisons on SummEval summarization and HANNA story evaluation, PRISM and its learned-baseline variant significantly improve agreement with human rankings over uncalibrated scores while remaining competitive with rubric-based methods. A controlled SummEval comparison yields similar agreement for rubric-derived quality probes and style probes, supporting calibration without reproducing rubric criteria. The learned coefficients reveal shared and opposing correction directions across judges.
