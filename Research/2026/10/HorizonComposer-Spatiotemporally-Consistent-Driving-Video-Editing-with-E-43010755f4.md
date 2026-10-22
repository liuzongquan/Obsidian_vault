---
title: "HorizonComposer: Spatiotemporally Consistent Driving Video Editing with Enriched Traffic Semantics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28829"
tags: ["HorizonComposer", "驾驶视频编辑", "时序一致性"]
---

# HorizonComposer: Spatiotemporally Consistent Driving Video Editing with Enriched Traffic Semantics

提出保留交通语义的驾驶视频编辑方法，通过混合数据与密集奖励抑制时序冲击，下游道路线分割提升5%。

[阅读原文](https://arxiv.org/abs/2610.28829)

## 内容

arXiv:2610.28829v1 Announce Type: new
Abstract: Instruction-guided video generative models offer a scalable solution for stress-testing autonomous driving systems by simulating diverse environmental conditions. However, driving scenes operate within a dense Operational Design Domain (ODD) governed by strict traffic semantics. When applied to global driving-condition edits, general-purpose instruction-guided video editors frequently corrupt these semantics, leading to structural hallucinations and ``temporal shock.'' This work distills and protects traffic semantics during video editing at three levels. First, we construct a hybrid dataset by combining temporally aligned real-world videos with synthetic edits, balancing foundational scene structure with unambiguous appearance signals. Second, during training, we adapt advantage conditioning from offline reinforcement learning to align the model using dense rewards. We extract dense, pixel-level rewards from the hybrid data to serve as a localized signal and actively steer generation toward structurally reliable pixels. Finally, our model mitigates temporal shock by introducing thinking frames, a transition mechanism that seamlessly reconciles static image conditioning with dynamic video context. Extensive experiments demonstrate that our method prevents the corruption of multi-actor dynamics, establishing state-of-the-art spatiotemporal consistency, yielding consistent user preference (39% relative improvement in content preservation and 12% in temporal consistency), and achieving a significant 5% gain in downstream road line segmentation and 7% gain in downstream multi-object detection.
