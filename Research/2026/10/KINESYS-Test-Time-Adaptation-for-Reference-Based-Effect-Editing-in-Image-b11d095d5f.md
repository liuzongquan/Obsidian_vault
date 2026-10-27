---
title: "KINESYS: Test-Time Adaptation for Reference-Based Effect Editing in Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33292"
tags: ["KINESYS", "参考图特效编辑", "测试时适配"]
---

# KINESYS: Test-Time Adaptation for Reference-Based Effect Editing in Images

KINESYS以参考感知与源感知反馈在测试时微调生成模型，实现参考图特效迁移并保持原内容，在源保持指标上优于现有编辑器。

[阅读原文](https://arxiv.org/abs/2610.33292)

## 内容

arXiv:2610.33292v1 Announce Type: new
Abstract: Visual effects are often easier to demonstrate via reference than to describe in words. We study effect-reference editing, where a reference image shows a desired visual effect and language identifies which properties should guide the edit. Existing single-pass editing techniques often fail to make fine-grained edits, resulting in unintended changes to source content or deviations from the reference effect. We introduce KINESYS, a test-time adaptation framework for effect-reference editing that combines reference-aware and source-aware feedback to transfer the desired effect while preserving the composition and content of the original shot. To ensure KINESYS can produce a diverse set of edits that preserve the source, we develop a robust optimization strategy in which the generative model is fine-tuned across multiple noise samples and optimization runs. Evaluation with VLM judges, source preservation metrics (LPIPS, TPIPS), and a user study shows that KINESYS outperforms state-of-the-art image editors in source preservation; on effect transfer, it remains competitive with Nano Banana 2 and outperforms open-weight editors.
