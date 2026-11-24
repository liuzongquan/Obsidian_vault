---
title: "Beyond Language Optimization: Enhancing Visual Representations for Radiology Report Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29783"
tags: ["放射报告生成", "GRPO", "视觉蒸馏"]
---

# Beyond Language Optimization: Enhancing Visual Representations for Radiology Report Generation

提出选择性区域视觉蒸馏框架，增强胸片报告生成中的异常识别并保持非目标发现性能。

[阅读原文](https://arxiv.org/abs/2611.29783)

## 内容

arXiv:2611.29783v1 Announce Type: new
Abstract: Accurate chest X-ray radiology report generation (RRG) requires recognizing clinically relevant abnormalities and accurately describing them. Although Group Relative Policy Optimization (GRPO) improves the clinical accuracy of generated reports, our analyses suggest limited improvements in visual representations for abnormality recognition. To address this limitation, we propose a selective regional visual distillation framework that enhances visual representations of challenging abnormalities while preserving existing visual capabilities. Specifically, we train a region-aware teacher with targeted supervision on challenging anatomical regions to acquire complementary visual knowledge. Rather than transferring all teacher features, we verify their utility through regional feature replacement and select only those that improve the original student's performance. We further introduce a Spatially Gated Residual Adapter (SGRA) to distill these verified features while minimizing interference with the student's existing visual representations. Experiments on MIMIC-CXR and IU-Xray demonstrate improved clinical report accuracy and region-level abnormality recognition across different multimodal large language model backbones, while largely preserving performance on non-target findings.
