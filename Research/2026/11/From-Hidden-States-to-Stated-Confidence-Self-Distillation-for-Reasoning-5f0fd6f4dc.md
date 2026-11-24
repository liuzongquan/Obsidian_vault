---
title: "From Hidden States to Stated Confidence: Self-Distillation for Reasoning Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.33290"
tags: ["Probe-SD", "置信度校准", "自蒸馏"]
---

# From Hidden States to Stated Confidence: Self-Distillation for Reasoning Models

提出探针引导自蒸馏Probe-SD，用隐状态线性探针覆盖模型自采样轨迹的口头置信度，Qwen3-14B域外ECE从0.542降至0.113。

[阅读原文](https://arxiv.org/abs/2609.33290)

## 内容

arXiv:2609.33290v2 Announce Type: replace
Abstract: Reinforcement learning with binary correctness rewards trains correctness, not calibrated confidence. The confidence that reasoning models verbalize is overconfident and tracks how willing a model is to commit to an answer rather than how likely the answer is to be right, so post-hoc rescaling rarely transfers. We look inside the model instead. On factual question answering, a linear probe on the hidden state between the chain of thought and the answer has 5-38x lower expected calibration error (ECE) than the verbalized score across four benchmarks and two model families. Since a probe needs hidden-state access, we introduce probe-guided self-distillation (Probe-SD): the probe scores the model's own sampled traces, each trace's stated confidence is overwritten with that score, and the base checkpoint is finetuned on the result, so the model itself states calibrated confidence at test time. On Qwen3-14B, Probe-SD cuts out-of-domain ECE from 0.542 to 0.113, beats post-hoc recalibration and self-distillation with sample-based labels, and keeps the confidence stated while reasoning consistent with the final score. Its question-level variant, Probe-SD-Q, lowers ECE further to 0.099, and the gains carry over to multiple-choice QA with shuffled options. The probe mainly separates questions the model knows from those it does not. As an answer selector it nearly ties majority voting, so we use it as a confidence, not a selector.
