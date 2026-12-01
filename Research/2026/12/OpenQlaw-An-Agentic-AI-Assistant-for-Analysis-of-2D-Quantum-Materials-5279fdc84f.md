---
title: "OpenQlaw: An Agentic AI Assistant for Analysis of 2D Quantum Materials"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.17043"
tags: ["OpenQlaw", "Agentic AI", "量子材料"]
---

# OpenQlaw: An Agentic AI Assistant for Analysis of 2D Quantum Materials

提出工具调用型Agent系统OpenQlaw，连接通用视觉语言编排器与物理感知专家，用于二维量子材料图像分析。

[阅读原文](https://arxiv.org/abs/2603.17043)

## 内容

arXiv:2603.17043v3 Announce Type: replace
Abstract: Physics-aware multimodal large language models (MLLMs) can localize and characterize two-dimensional (2D) material flakes from optical microscopy images, producing rich candidate observations and scientific reasoning. However, downstream workflows also require reliable operations over these outputs, including counting, selection, measurement, and rendering. We present OpenQlaw, a tool-using agentic artificial intelligence (AI) system that connects a general vision-language orchestrator with Physics-Aware Instruction Tuning (QuPAINT), a physics-aware domain expert. Through evaluation on fully reviewed optical microscopy images, we show that summary counts derived from longer free-form candidate enumerations can become inconsistent with the underlying returned observations. Controlled replay experiments further show that structuring the same observations alone does not resolve this behavior, while deterministic delegation returns the exact requested record count in all cohort trials. To address this, we introduce State-Grounded OpenQlaw, which converts expert outputs into image-scoped observation records and performs deterministic scientific operations over explicitly identified records with refusal conditions when required information is unavailable. This preserves the expert's original analysis while making downstream operations exact over the selected record and independently evaluable from candidate-list discrepancies.
