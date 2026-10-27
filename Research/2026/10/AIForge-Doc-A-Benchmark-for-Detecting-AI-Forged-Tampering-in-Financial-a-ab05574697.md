---
title: "AIForge-Doc: A Benchmark for Detecting AI-Forged Tampering in Financial and Form Documents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.20569"
tags: ["AIForge-Doc", "文档伪造", "扩散修复"]
---

# AIForge-Doc: A Benchmark for Detecting AI-Forged Tampering in Financial and Form Documents

发布首个金融表单AI伪造基准，现有检测器在扩散修复篡改上性能显著下降。

[阅读原文](https://arxiv.org/abs/2602.20569)

## 内容

arXiv:2602.20569v2 Announce Type: replace
Abstract: We present AIForge-Doc, the first dedicated benchmark targeting exclusively diffusion-model-based inpainting in financial and form documents with pixel-level annotation. Existing document forgery datasets rely on traditional digital editing tools (e.g., Adobe Photoshop, GIMP), creating a critical gap: state-of-the-art detectors are blind to the rapidly growing threat of AI-forged document fraud. AIForge-Doc addresses this gap by systematically forging numeric fields in real-world receipt and form images using two AI inpainting APIs -- Gemini 2.5 Flash Image and Ideogram v2 Edit -- yielding 4,061 forged images from four public document datasets (CORD, WildReceipt, SROIE, XFUND) across nine languages, annotated with pixel-precise tampered-region masks in DocTamper-compatible format. We benchmark three representative detectors -- TruFor, DocTamper, and a zero-shot GPT-4o judge -- and find that all existing methods degrade substantially: TruFor achieves AUC=0.751 (zero-shot, out-of-distribution) vs. AUC=0.96 on NIST16; DocTamper achieves AUC=0.563 vs. AUC=0.98 in-distribution, with pixel-level IoU=0.020; GPT-4o achieves only 0.509 -- essentially at chance -- confirming that AI-forged values are indistinguishable to automated detectors and VLMs. These results demonstrate that AIForge-Doc represents a qualitatively new and unsolved challenge for document forensics.
