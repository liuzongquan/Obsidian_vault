---
title: "Vorch-IR: Long-Form Unified Multimodal Identity Replacement Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.05648"
tags: ["Vorch-IR", "视频身份替换", "LTX2"]
---

# Vorch-IR: Long-Form Unified Multimodal Identity Replacement Video Generation

Vorch-IR统一支持单人与双人身份替换及可选背景替换，用指令指定参考图角色，可延至分钟级。

[阅读原文](https://arxiv.org/abs/2608.05648)

## 内容

arXiv:2608.05648v2 Announce Type: replace
Abstract: Video identity replacement seeks to transfer the identities of one or more subjects while preserving the motion, expressions, and temporal structure of a driving video. Existing methods largely target single-person settings and often require task-specific structural controls, such as masks or pose representations, limiting their flexibility in general multimodal editing systems. Progress on multi-person replacement is further constrained by the scarcity of paired training data. We present Vorch-IR, a unified framework that supports single- and dual-person identity replacement, with optional background replacement, in a single model. Built on LTX2, Vorch-IR jointly conditions on a driving video, indexed reference images, and a textual editing instruction. The reference images need not match the pose, layout, or spatial configuration of the driving video: their roles as subject or background references are specified through the instruction. Dense visual conditions are fused through self-attention, while a vision-language context establishes semantic correspondence through cross-attention. We further develop an automatic data construction pipeline that synthesizes paired supervision for all four editing settings. Experiments using automatic metrics and pairwise human evaluation demonstrate strong identity preservation, motion fidelity, and temporal coherence across diverse scenarios. A temporal overlapping inference strategy additionally extends the short-clip model to minute-long generation without autoregressive continuation.
