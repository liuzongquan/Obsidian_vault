---
title: "HandwritingAgent: Language-Driven Handwriting Synthesis in Scalable Vector Space"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.18788"
tags: ["HandwritingAgent", "手写合成", "SVG笔画"]
---

# HandwritingAgent: Language-Driven Handwriting Synthesis in Scalable Vector Space

提出语言驱动的手写生成智能体，在SVG空间以参考风格自回归生成笔画序列，无需风格专项训练。

[阅读原文](https://arxiv.org/abs/2606.18788)

## 内容

arXiv:2606.18788v2 Announce Type: replace-cross
Abstract: Teaching machines to emulate natural handwriting styles remains an open challenge, as it requires synthesizing stroke sequences that dynamically vary in shape, texture, pressure and script - not only across individuals, but also within a single person's handwriting. Attempts at this challenge have largely explored deep learning methods in both online and offline settings. However, these approaches are often constrained by style-specific architectural choices, heavy reliance on large datasets, high compute costs, and a lack of flexible control over writing styles through natural language. To this end, we introduce HandwritingAgent, a language-driven agent that can synthesize natural handwriting sequences directly in Scalable Vector Graphics (SVG) format with no need for style-specific training. The agent leverages a large reasoning model to geometrically analyse and autoregressively generate target handwritten glyphs as stroke sequences in a discrete grid canvas environment. Generation is conditioned on texts provided in either conversational or non-conversational mode, along with a reference handwriting-style image. Experiments on diverse handwriting tasks spanning imitation, recognition, multi-lingual handwriting synthesis, and generation of complex handwritten maths and science expressions indicate substantial improvement in performance, with HandwritingAgent matching or surpassing state-of-the-art generative handwriting models, while providing a more efficient, controllable, and generalizable synthesis method.
