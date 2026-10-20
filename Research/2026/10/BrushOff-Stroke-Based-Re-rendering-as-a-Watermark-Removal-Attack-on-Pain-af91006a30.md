---
title: "BrushOff: Stroke-Based Re-rendering as a Watermark Removal Attack on Painting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 63
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26682"
tags: ["BrushOff", "水印去除攻击", "笔画重绘"]
---

# BrushOff: Stroke-Based Re-rendering as a Watermark Removal Attack on Painting

论文提出BrushOff用笔画渲染重绘去除绘画水印，VINE检测率从97.8%降至1.8%，并分析何种信号能在重绘下存活。

[阅读原文](https://arxiv.org/abs/2610.26682)

## 内容

arXiv:2610.26682v1 Announce Type: new
Abstract: Invisible watermarks are used to mark who owns a painting. We show that a simple attack removes the most robust one we test. The attack redraws the watermarked painting with brush strokes, using a pretrained stroke-based renderer. We call this attack BrushOff. It needs no training, no knowledge of the watermark, and no generative model. We test four watermarks on 500 paintings from five styles. VINE, a recent watermark built to survive image editing, survives all 14 conventional distortions we test, with at least 97.8% detection. Repainting lowers its detection to 1.8%, while the output keeps a no-reference quality score close to that of the clean paintings. Diffusion regeneration can also remove VINE, but at the same removal level it moves the image twice as far from the painting in DreamSim distance, and it changes what the painting shows. Because the renderer draws a countable number of strokes, we can control the attack strength step by step. Finally, we test what kind of signal survives. A simple probe that stores bits in the relative brightness of neighboring regions survives repainting, while a probe that uses absolute brightness does not. The same probe fails under diffusion regeneration, while VINE fails under repainting. Robustness to these two attacks is therefore a separate property, and benchmarks should test both.
