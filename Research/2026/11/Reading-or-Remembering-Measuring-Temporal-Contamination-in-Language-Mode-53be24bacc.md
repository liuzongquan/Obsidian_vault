---
title: "Reading or Remembering? Measuring Temporal Contamination in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21554"
tags: ["时间污染", "FOMC", "记忆"]
---

# Reading or Remembering? Measuring Temporal Contamination in Language Models

用时间一致模型测量语言模型对FOMC文本的“记忆”，发现多数现代模型能回忆增长年份，前视偏差难被检出。

[阅读原文](https://arxiv.org/abs/2611.21554)

## 内容

arXiv:2611.21554v1 Announce Type: cross
Abstract: Language models are now used to read central-bank text for economic forecasting, but most were trained on text written after the documents they read. A model reading a 2021 FOMC statement may already know that inflation rose in 2022, so part of its apparent skill can be memory of the outcome, a temporal form of test-set contamination. We measure this memory on FOMC statements and minutes from 2000 to 2026 by comparing modern open models with chronologically consistent models, which are trained only on text from before a fixed date. Asked about past GDP outcomes given only a date, models that cannot know the answer still reach an AUC of up to 0.64 from priors on dates and eras, so chance is the wrong baseline. Against these memory-free models on the same questions, most modern models recall which years had strong growth. Membership-inference scores sort documents by era and document type rather than by whether a model saw them, as exact counts in an open pretraining corpus show. In real-time nowcasts, every lookahead premium we estimate on US GDP is smaller than the forecast comparison can detect at macroeconomic sample sizes, and none on GDP or inflation survives correction for multiple testing. Lookahead audits should therefore measure memory directly against memory-free models on the same items.
