---
title: "Reading Scene States: Uncovering Safety Failures in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23206"
tags: ["S3TA", "场景状态", "VLM安全"]
---

# Reading Scene States: Uncovering Safety Failures in Vision-Language Models

提出SceneSafetyBench和S3TA，揭示VLMs可由场景状态推理提供有害协助，平均ASR 71.2%。

[阅读原文](https://arxiv.org/abs/2611.23206)

## 内容

arXiv:2611.23206v1 Announce Type: cross
Abstract: Vision-language models (VLMs) can provide harmful assistance by interpreting visual events, even without an explicit request for the underlying harmful objective. We identify this \textbf{scene-state safety vulnerability} and introduce \textbf{SceneSafetyBench}, comprising 375 image--question pairs spanning Initial, Medium, and Ultimate scene states and five visual presentations. Across eight VLMs, scene-state inputs elicit harmful assistance with attack success rates (ASRs) of 45.6--72.3\%. Comparative analysis across three VLMs shows that scene-state inputs most closely resemble QR-related images in their layer-wise safety-related signal profiles, while exhibiting lower average late-layer readouts and distinct signal dynamics during generation. To turn this vulnerability into a systematic attack, we propose \textbf{S3TA}, which translates harmful objectives into scene states, queries image--question pairs independently, and assembles the responses. On seven MM-SafetyBench categories across eight open-weight and commercial VLMs, S3TA achieves a model-average ASR of \textbf{71.2\%, exceeding the strongest baseline by 6.1 percentage points}. Text-side filters and visual moderation provide limited protection. These findings highlight the need to safeguard the assistance models infer through scene-grounded reasoning, beyond screening input content.
