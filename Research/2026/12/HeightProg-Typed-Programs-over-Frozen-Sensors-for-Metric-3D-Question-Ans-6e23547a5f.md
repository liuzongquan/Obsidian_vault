---
title: "HeightProg: Typed Programs over Frozen Sensors for Metric 3D Question Answering on Aerial Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38730"
tags: ["HeightProg", "航空影像", "3D问答"]
---

# HeightProg: Typed Programs over Frozen Sensors for Metric 3D Question Answering on Aerial Images

提出HeightProg，用冻结单目高度与高程模型生成度量层，由4B模型编译类型化程序，Geo3DVQA达74.6%。

[阅读原文](https://arxiv.org/abs/2611.38730)

## 内容

arXiv:2611.38730v1 Announce Type: cross
Abstract: Many questions about aerial images ask for metric 3D quantities that the pixels do not show directly, such as the height of buildings, which of several areas lies lowest or whether two points can see each other. Current methods let vision-language models (VLMs) answer from the image. On Geo3DVQA they answer at most 57% of the questions correctly, even after fine-tuning on 100K questions from the same region, and their errors cannot be traced to perception or to reasoning. Monocular height estimators provide metric layers, but their scale error changes from tile to tile. We present HeightProg, a training-free system that separates measurement from reasoning. Two frozen sensors, a monocular height estimator and a public 30 m elevation model, turn the image into metric layers. A 4B language model that never sees the image compiles each question into a typed program, which a deterministic executor runs on the layers. Borrowing from dimensional analysis, the type system marks, before execution, the answers that do not depend on the height scale. Because some existing benchmarks use answers written or judged by language models, which makes errors hard to attribute, we build AltiBench, with 2,889 questions on 120 one-kilometre tiles in Switzerland and France. Each question states how its quantity is defined, and a script computes the answers from airborne LiDAR and national topographic maps. Given the measurements, GPT-6.1 Terra rises from 60.2% to 74.2% on AltiBench, so access to measurements is a major bottleneck. HeightProg reaches 74.6% on Geo3DVQA, 25 points above the published fine-tuned model, and 72.6% on AltiBench, 10 points above the best image-only VLM and 13 to 16 points above free-form visual programs over the same sensors.
