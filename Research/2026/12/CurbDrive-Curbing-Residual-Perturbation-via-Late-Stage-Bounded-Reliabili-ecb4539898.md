---
title: "CurbDrive: Curbing Residual Perturbation via Late-Stage Bounded Reliability Fusion for Safe End-to-End Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01597"
tags: ["CurbDrive", "端到端驾驶", "安全适配"]
---

# CurbDrive: Curbing Residual Perturbation via Late-Stage Bounded Reliability Fusion for Safe End-to-End Driving

提出CurbDrive轻量安全适配框架，用后段有界可靠性融合与风险窗口非对称监督，将Bench2Drive 220路线驾驶分数由78.34提至82.49。

[阅读原文](https://arxiv.org/abs/2612.01597)

## 内容

arXiv:2612.01597v1 Announce Type: new
Abstract: Even strong vision-only end-to-end driving planners, despite reliable routine cruising, remain vulnerable in short-horizon, safety-critical closed-loop interactions such as abrupt braking and tight-clearance maneuvers. Full retraining or large-teacher distillation is costly and risks eroding native capabilities. We present CurbDrive, a lightweight plug-in safety adaptation framework for frozen end-to-end planners without a separate external teacher during adaptation. Through 11-variant closed-loop ablations and layer-wise diagnostics, we isolate two failure modes of naive agent-level fusion in multi-layer planning decoders: injecting agent-level cues into early-to-intermediate layers--even with gating and a 15% cap--amplifies frozen-layer query drift and underperforms tail fusion in Driving Score (DS) on our 54-route ablation panel, whereas removing gating and capping at the tail layers triggers outlier residual spikes and closed-loop regression. These diagnostics are consistent with early visual-attention perturbation leading to late braking, while ego-history inertia drives erroneous acceleration in sudden risk windows. CurbDrive addresses both bottlenecks. Late-Stage Bounded Reliability Fusion confines compact interaction and forecast readouts to the tail decoder layers under reliability gating, explicit zero-target fallback, and a stop-gradient 15% relative norm cap; Risk-Window Asymmetric Safety Supervision combines PID-aligned longitudinal braking, heading-corrected geometric clearance, anti-inertia history dropout, and clean-window speed preservation. Instantiated on Orion-Lite with +0.995% parameters and +2.32% latency, CurbDrive raises Bench2Drive 220-route DS from 78.34 to 82.49 (+4.15), improves Strict Success Rate by +7.73 pp, cuts collisions by 22.1%, and boosts emergency braking from 66.67% to 78.33%. Code will be made publicly available upon publication.
