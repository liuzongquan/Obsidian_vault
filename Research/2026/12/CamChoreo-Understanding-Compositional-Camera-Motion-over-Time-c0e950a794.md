---
title: "CamChoreo: Understanding Compositional Camera Motion over Time"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10932"
tags: ["CamChoreo", "镜头运动理解", "CamDistill"]
---

# CamChoreo: Understanding Compositional Camera Motion over Time

提出时序组合式镜头运动理解任务与4229段标注基准CamChoreo，并给出蒸馏3D基础模型知识的CamDistill，推理延迟降约36%。

[阅读原文](https://arxiv.org/abs/2608.10932)

## 内容

arXiv:2608.10932v3 Announce Type: replace-cross
Abstract: Camera motion within a continuous shot can change over time and combine multiple movements, yet existing evaluations reduce it to clip-level labels. We study temporally grounded, compositional camera motion understanding. To our knowledge, this is the first task formulation requiring models to localize variable-length motion intervals and identify the complete set of direction-aware movements active in each interval. We introduce CamChoreo, a benchmark of 4,229 diverse single-shot clips with expert temporal annotations over 20 direction-aware labels, together with a separate training corpus of approximately 43K clips. Over half of the benchmark clips contain multiple intervals, and nearly half of the intervals contain simultaneous movements. Current vision-language models (VLMs) struggle on this task, while supervised fine-tuning (SFT) on our training corpus establishes strong baselines. To further improve recognition, we propose CamDistill, which transfers cross-frame geometric knowledge from a frozen 3D foundation model into a lightweight camera-token branch. The branch predicts per-frame camera representations from intermediate frozen visual features and aligns them with the teacher's camera tokens, removing the 3D model at inference. On CamChoreo, it improves frame-level micro F1 over same-data SFT by 5.4/3.7 points with 4B/8B backbones. It closely approaches CamInject, a direct geometric feature-injection baseline, while reducing inference latency by approximately 36%. CamDistill-8B also achieves strong zero-shot transfer to CameraBench and CameraMotionVQA. We will publicly release CamChoreo, the training corpus, and all models to support future research on temporally grounded, compositional camera motion understanding. Project page: https://ddz16.github.io/cammotion.github.io/.
