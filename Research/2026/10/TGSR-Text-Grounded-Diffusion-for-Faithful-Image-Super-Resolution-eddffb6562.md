---
title: "TGSR: Text-Grounded Diffusion for Faithful Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14281"
tags: ["TGSR", "超分辨率", "文本幻觉"]
---

# TGSR: Text-Grounded Diffusion for Faithful Image Super-Resolution

论文提出TGSR，测试时抑制超分中易幻觉文本区域，识别精度提升17.68点。

[阅读原文](https://arxiv.org/abs/2610.14281)

## 内容

arXiv:2610.14281v1 Announce Type: new
Abstract: Diffusion models have achieved remarkable success in image super-resolution (SR) by leveraging strong generative priors to enhance perceptual quality. However, for textual content, these priors often produce text hallucinations: non-existent or distorted text, which alter scene semantics and compromise model reliability. While recent methods focus on enhancing text generation, they do so indiscriminately, leaving hallucinations fundamentally unresolved. We argue the core problem is a lack of selective control. Therefore, we reformulate text SR as a selective generation problem: text is resolved only when reliable generation is expected, while other scene content is fully super-resolved. We introduce TGSR (Text-Grounded Super-Resolution), a test-time framework that progressively identifies and suppresses likely hallucinated text regions during generation. To enable this, we train dedicated detectors on a large-scale dataset curated from diverse diffusion-based SR outputs. TGSR consistently improves text fidelity across multiple backbones, increasing recognition precision by up to 17.68 points without degrading perceptual quality, underscoring the value of selective control in generative SR.
