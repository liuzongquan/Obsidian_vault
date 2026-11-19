---
title: "OracleZoom: Reference-Constrained Recursive Image Super-Resolution Beyond Ground Truth"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06490"
tags: ["OracleZoom", "递归超分", "自蒸馏"]
---

# OracleZoom: Reference-Constrained Recursive Image Super-Resolution Beyond Ground Truth

提出OracleZoom借跨尺度损失把深度递归放大预测投影回最近真值，七个数据集CLIPIQA均优于Chain-of-Zoom。

[阅读原文](https://arxiv.org/abs/2609.06490)

## 内容

arXiv:2609.06490v2 Announce Type: replace-cross
Abstract: Recursive image Super-Resolution (SR) reaches extreme magnification by feeding each prediction back into the same model, like zooming into an image again and again. Real ground truth for deep zooms is impractical to capture (a full $256\times$ target would be a 52 GB image), so predictions at deeper zooms have no supervision. Yet the last ground-truth image still contains the region that every deeper zoom magnifies. OracleZoom turns this region into a training signal. Inspired by on-policy self-distillation, the model trains on its own prediction for one recursive step ($4\times \rightarrow 16\times$), and a cross-scale loss projects each $16\times$ prediction back to the last ground truth at $4\times$. This projection can verify only coarse content, so a no-reference quality objective guides the remaining fine detail, and a latent prior stops this objective from adding hallucinated artifacts. On seven datasets, OracleZoom achieves the highest CLIPIQA at every zoom depth (mean 0.713 vs. 0.621 for Chain-of-Zoom), with the largest gains at the deepest zooms, even though training stops at $16\times$ and optimizes a different quality metric. Pooled over two ground-truth-anchored judges, this added detail comes at the same hallucination rate as Chain-of-Zoom at $16\times$ and a lower rate at $4\times$, and removing the cross-scale loss raises hallucination at $16\times$.
