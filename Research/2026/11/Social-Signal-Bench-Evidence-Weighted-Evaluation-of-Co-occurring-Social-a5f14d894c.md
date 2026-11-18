---
title: "Social Signal Bench: Evidence-Weighted Evaluation of Co-occurring Social Signals in Video and Audio"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22704"
tags: ["Social Signal Bench", "社交信号", "EW-F1"]
---

# Social Signal Bench: Evidence-Weighted Evaluation of Co-occurring Social Signals in Video and Audio

发布47小时密集标注的共现社交信号基准，并提出按标注者证据加权的EW-F1评价指标。

[阅读原文](https://arxiv.org/abs/2611.22704)

## 内容

arXiv:2611.22704v1 Announce Type: new
Abstract: Recognizing social signals such as interest and hesitation requires interpreting context-dependent behaviors that may co-occur in conversation. Existing affective computing benchmarks rarely evaluate such co-occurring signals, and conventional multi-label F1 overlooks semantic relationships and annotator disagreement. We introduce Social Signal Bench, a 47-hour densely annotated benchmark for the evaluation of social signal recognition and engagement, comprising two datasets: Social Signal Bench Video (25 hours), covering ten social signals in audiovisual recordings, and Social Signal Bench Audio (22 hours), covering six signals in audio-only recordings. Each dataset pairs a public training set of online conversational video, of which 10 hours are expert-annotated and the remainder pseudo-labeled, with a private expert-labeled test set spanning four conversational domains. We also propose Evidence-Weighted F1 (EW-F1), which weights reference labels by annotator evidence and assigns graded credit to semantically related predictions through optimal per-clip matching. Controlled perturbations demonstrate that EW-F1 distinguishes semantically related errors from unrelated ones, unlike conventional F1. Under a shared evaluation protocol, 7B open models post-trained on Social Signal Bench outperform general-purpose frontier models on video and match them on audio.
