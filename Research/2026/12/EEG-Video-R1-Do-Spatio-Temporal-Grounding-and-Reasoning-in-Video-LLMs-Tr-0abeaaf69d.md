---
title: "EEG-Video-R1: Do Spatio-Temporal Grounding and Reasoning in Video-LLMs Transfer to Brain Signals?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38342"
tags: ["EEG-Video-R1", "脑电信号", "Video-LLM"]
---

# EEG-Video-R1: Do Spatio-Temporal Grounding and Reasoning in Video-LLMs Transfer to Brain Signals?

把脑电渲染为视频接入Video-LLM并做自适应训练，七个EEG基准平均准确率73.2%，超最强基线6.5点。

[阅读原文](https://arxiv.org/abs/2611.38342)

## 内容

arXiv:2611.38342v1 Announce Type: new
Abstract: Video large language models (Video-LLMs) excel at reasoning and spatio-temporal grounding in videos, but it is unclear whether these capabilities extend to brain signals for which no reasoning or grounding annotations exist. We study this question for electroencephalography (EEG), a long multichannel recording of brain activity. We render each recording as a video that a pre-trained Video-LLM can process through its existing visual pathway. We adapt the model through mid-training, reasoning self-training, and reinforcement learning, without reasoning or grounding annotations. We introduce EEG-Video-R1, a Video-LLM adapted to EEG, trained using 15K EEG recordings which achieves 73.2% accuracy across seven EEG benchmarks, exceeding the strongest baseline by 6.5 percentage points. We assess grounded question answering, spatio-temporal localization, and event spotting using expert localization annotations reserved for evaluation. Grounded question answering accuracy improves from 16.4% for the pre-trained Video-LLM to 67.3% after adaptation, above the best baseline (58.8%). Temporal masking and spatial mirroring further support the model's reliance on relevant signal evidence. We release the code and dataset.
