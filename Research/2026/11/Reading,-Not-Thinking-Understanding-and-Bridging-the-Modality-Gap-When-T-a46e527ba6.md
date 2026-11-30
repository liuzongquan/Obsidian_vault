---
title: "Reading, Not Thinking: Understanding and Bridging the Modality Gap When Text Becomes Pixels in Multimodal LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.09095"
tags: ["模态差距", "文本图像", "自蒸馏"]
---

# Reading, Not Thinking: Understanding and Bridging the Modality Gap When Text Becomes Pixels in Multimodal LLMs

诊断多模态模型文字图像输入性能下降源于推理被抑制，自蒸馏使图像模式准确率提升超50%。

[阅读原文](https://arxiv.org/abs/2603.09095)

## 内容

arXiv:2603.09095v4 Announce Type: replace
Abstract: Multimodal large language models (MLLMs) can process text presented as images, yet they often perform worse than when the same content is provided as textual tokens.
We systematically diagnose this ``modality gap'' by evaluating seven MLLMs across seven benchmarks in five input modes, spanning both synthetically rendered text and realistic document images from arXiv PDFs to Wikipedia pages.
We find that the gap is highly sensitive to rendering choices such as font and resolution, and that natural document images often exhibit much smaller gaps, suggesting the performance difference partly reflects evaluation artifacts rather than fundamental limitations.
Through a grounded-theory error analysis of over 5,000 examples, we identify the primary cause: image input alone suppresses reasoning effort, with most models producing 8.6--85$\times$ shorter outputs that skip step-by-step computation or reasoning.
The reluctance to reason, not a failure of perception or knowledge retrieval, drives the performance gap, particularly on tasks requiring multi-step reasoning.
We show that a simple lightweight self-distillation method by fine-tuning models on their own text-mode reasoning traces paired with image inputs closes this gap, raising image-mode accuracy to match or exceed text-mode performance with over 50\% improvement, and the gains transfer to unseen benchmarks without catastrophic forgetting.
Overall, our results and analyses provide a systematic understanding of the modality gap and suggest a practical path toward improving visual text understanding in multimodal language models.
