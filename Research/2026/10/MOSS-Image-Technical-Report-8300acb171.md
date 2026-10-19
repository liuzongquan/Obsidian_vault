---
title: "MOSS-Image Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23374"
tags: ["MOSS-Image", "开源T2I", "长文本渲染"]
---

# MOSS-Image Technical Report

发布MOSS-Image技术报告：5B单流DiT加意图感知提示增强，中英长文本平均覆盖率96.3%，并公开模型与评测集。

[阅读原文](https://arxiv.org/abs/2610.23374)

## 内容

arXiv:2610.23374v1 Announce Type: new
Abstract: Recent closed-source image generation systems can produce diverse visual content from simple compositions to information-dense graphics, yet open-weight text-to-image models still struggle with dense text and intricate layouts. To narrow this gap, we introduce MOSS-Image, an open generation system that combines high-fidelity visual synthesis with intent-aware composition. First, we pretrain a 5B single-stream diffusion transformer (DiT) from scratch with a carefully designed recipe, enabling bilingual long-form text rendering and precise layout control. Second, we develop an intention-aware agentic prompt enhancement (PE) module that translates diverse user requests into detailed content and layout specifications. Together, they enable MOSS-Image to generate text-rich and layout-coherent images. We further introduce LongLongTextBench (LLTB) for evaluating long-form English and Chinese text rendering, and RealLayoutArena (RLA) for end-to-end layout-rich generation. MOSS-Image achieves state-of-the-art performance among open-weight models on LLTB, with an average text coverage of 96.3%. On RLA, MOSS-Image ranks second in the end-to-end system comparison, while its backbone ranks first among generators evaluated with shared enhanced prompts. We will release the model, training recipe, and evaluation framework to support further research and promote the text-to-image community.
