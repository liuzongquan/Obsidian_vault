---
title: "Radioactive Feedback: Tracing Models Trained by Label-Only LLM Supervision"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15685"
tags: ["放射性反馈", "蒸馏溯源", "水印"]
---

# Radioactive Feedback: Tracing Models Trained by Label-Only LLM Supervision

提出Radioactive Feedback，在LLM-as-Judge标量奖励中编码行为偏好模式，使仅标签蒸馏的学生模型可被黑盒检测。

[阅读原文](https://arxiv.org/abs/2610.15685)

## 内容

arXiv:2610.15685v1 Announce Type: new
Abstract: Conventional distillation transfers capability through teacher-generated demonstrations. LLM-as-a-Judge knowledge distillation offers a distinct and increasingly practical alternative. In the label-only variant studied here, the student generates every response and improves from scalar scores alone. Prior work shows that this non-demonstrative feedback can improve student capability, but it creates a fundamentally different provenance problem. No teacher-generated answer enters the student's training set, so any evaluator-specific trace must pass through a low-bandwidth reward signal rather than copied text. Existing watermarks and distillation detectors do not cover this score-only channel. We introduce Radioactive Feedback, which encodes a registered pattern of behavioral preferences in the rewards themselves. The evaluator applies bounded pointwise adjustments to quality-qualified responses, allowing repeated optimization to transfer the pattern to a student trained by another party. Experiments on code and mathematics show that the registered preferences transfer through scores alone and across datasets, enabling black-box detection against a fixed reference pool.
