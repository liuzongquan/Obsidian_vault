---
title: "Grounding the Ungroundable: Answers, Masks, and Absences in Zero-Shot VQA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38665"
tags: ["VistaQA", "零样本VQA", "假前提"]
---

# Grounding the Ungroundable: Answers, Masks, and Absences in Zero-Shot VQA

用开源模型链完成回答、掩码与前提质疑，VistaQA得分54.65超最佳公开系统，主要来自假前提识别。

[阅读原文](https://arxiv.org/abs/2611.38665)

## 内容

arXiv:2611.38665v1 Announce Type: new
Abstract: A hallmark of a deployable vision-language system is that it answers a question about an image, grounds the answer in pixels, and recognizes when the object asked about is absent. The last of these remains fragile in the strongest published systems, which pair one vision-language model with a promptable segmenter and trust that model alone to notice a false premise. We present a zero-shot chain of open-weight models that answers, grounds, and then doubts the premise, and evaluate it on VistaQA, where 27% of questions ask about something absent. Qwen3.6-27B answers and boxes its evidence, SAM3 turns the boxes into masks, a separate Qwen3-VL-8B pass, blind to the answer, checks the premise, and a guarded rule raises under-counted answers. We made all configuration decisions using an external 560-question proxy set and finalized the setup before evaluating VistaQA. With the AWQ build of the benchmark's judge, our entry scores 54.65 GROVE (54.43 with the unquantized model) against 45.53 for the best published system (GPT-5.4-Thinking + SAM3), mostly through false-premise questions (75.2 vs. 47.9). The lesson for deployment is that a grounded answering system gains most of its edge by recognizing when there is nothing to ground.
