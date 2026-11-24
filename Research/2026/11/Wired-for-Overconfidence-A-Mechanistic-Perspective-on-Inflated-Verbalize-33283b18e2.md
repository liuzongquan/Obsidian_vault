---
title: "Wired for Overconfidence: A Mechanistic Perspective on Inflated Verbalized Confidence in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.01457"
tags: ["过度自信", "机制可解释", "校准"]
---

# Wired for Overconfidence: A Mechanistic Perspective on Inflated Verbalized Confidence in LLMs

对LLM口头置信度虚高做电路级分析，定位到中后层少量MLP块与注意力头写入置信膨胀信号，并据此做推理时重校准。

[阅读原文](https://arxiv.org/abs/2604.01457)

## 内容

arXiv:2604.01457v4 Announce Type: replace
Abstract: Large language models are often not just wrong, but \emph{confidently wrong}: when they produce factually incorrect answers, they tend to verbalize overly high confidence rather than signal uncertainty. Such verbalized overconfidence can mislead users and weaken confidence scores as a reliable uncertainty signal, yet its internal mechanisms remain poorly understood. We present a circuit-level mechanistic analysis of this inflated verbalized confidence in LLMs, organized around three axes: capturing verbalized confidence as a differentiable internal signal, identifying the circuits that causally inflate it, and leveraging these insights for targeted inference-time recalibration. Across two instruction-tuned LLMs on three datasets, we find that a compact set of MLP blocks and attention heads, concentrated in middle-to-late layers, consistently writes the confidence-inflation signal at the final token position. We further show that targeted inference-time interventions on these circuits substantially improve calibration. Together, our results suggest that verbalized overconfidence in LLMs is driven by identifiable internal circuits and can be mitigated through targeted intervention.
