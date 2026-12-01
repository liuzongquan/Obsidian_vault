---
title: "OpenVeil: detect, verify and mosaic people in video datasets before release, with an interactive human review tool"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39092"
tags: ["OpenVeil", "人物打码", "视频数据集"]
---

# OpenVeil: detect, verify and mosaic people in video datasets before release, with an interactive human review tool

开源OpenVeil用开放词汇检测和LoRA分类器检测并马赛克人物，在5,080万帧奶牛场视频中覆盖全部172人。

[阅读原文](https://arxiv.org/abs/2611.39092)

## 内容

arXiv:2611.39092v1 Announce Type: new
Abstract: Video recorded on farms, in factories and in laboratories has value beyond the study it was made for: labelled, it trains behaviour and event detectors; unlabelled, it can pre-train video encoders and world models for its domain. The same footage shows staff and visitors, and it cannot be released until they are hidden. Face blurring does not hide them: people at work are seen from above, from behind, or only as a pair of boots behind a pen wall. Whole-body detectors either miss people or cover the animals under study, and nobody can look through millions of frames. OpenVeil is an open-source tool for this problem. Grounding DINO, an open-vocabulary detector, proposes person boxes at a threshold low enough to miss almost no one, and a DINOv3 crop classifier adapted with low-rank adaptation (LoRA) rejects the false proposals. A local review tool then turns a reviewer's decisions into corrections. We used OpenVeil to mask a public calf-behaviour dataset of 1,173 videos (50.8 million frames) from two dairy farms. The detector ran on 5% of frames, and the logged review took one author about 2.4 h. On 731 human-checked frames, OpenVeil covered all 172 people, with a false mosaic box on 3.3% of frames. When the alternative detectors were limited to the same false-box rate, the best of them covered 126 people, and Grounding DINO alone covered 71. A face detector found a face for only 66 people. The boxes of this test set were drawn while checking the pipeline's own proposals. Code and verifier weights are public.
