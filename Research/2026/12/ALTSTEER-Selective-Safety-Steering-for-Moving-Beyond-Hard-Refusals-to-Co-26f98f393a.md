---
title: "ALTSTEER: Selective Safety Steering for Moving Beyond Hard Refusals to Constructive Alternatives"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30197"
tags: ["ALTSTEER", "激活引导", "安全对齐"]
---

# ALTSTEER: Selective Safety Steering for Moving Beyond Hard Refusals to Constructive Alternatives

提出ALTSTEER推理时安全引导，用拒绝相关内部信号决定干预时机并分阶段转向建设性安全替代。

[阅读原文](https://arxiv.org/abs/2608.30197)

## 内容

arXiv:2608.30197v2 Announce Type: replace
Abstract: Safety alignment is essential for deploying large language models, requiring systems to prevent harmful compliance while preserving helpfulness on benign requests. Activation steering offers a training-free inference-time approach to safety control, but effective safety steering requires addressing two coupled questions: when to intervene and how generation should be shaped after intervention. However, existing safety steering methods remain limited along both dimensions, as their triggering mechanisms can be unstable across domains and refusal-oriented steering often yields rigid refusals rather than constructive safe guidance. To address these limitations, we propose ALTSTEER, an inference-time framework that couples selective intervention with refusal-anchored constructive redirection within a single inference pass. ALTSTEER uses an internal refusal-relevant signal to decide when to steer, and applies staged steering to shift generation from refusal-oriented control toward constructive alternatives. Evaluations on Llama-3.1 and Qwen2.5 show that ALTSTEER preserves benign utility while improving constructive safe-completion behavior, especially on models that otherwise tend to produce short refusals for harmful requests.
