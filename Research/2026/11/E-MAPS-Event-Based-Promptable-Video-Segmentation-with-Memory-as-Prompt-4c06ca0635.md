---
title: "E-MAPS: Event-Based Promptable Video Segmentation with Memory-as-Prompt"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33017"
tags: ["E-MAPS", "事件相机", "视频分割"]
---

# E-MAPS: Event-Based Promptable Video Segmentation with Memory-as-Prompt

提出E-MAPS将可提示分割器迁移到事件流，用记忆即提示实现事件视频目标分割。

[阅读原文](https://arxiv.org/abs/2611.33017)

## 内容

arXiv:2611.33017v1 Announce Type: new
Abstract: RGB-based video object segmentation (VOS) remains brittle under fast motion and adverse illumination. Event cameras preserve signal under blur and challenging exposure, but provide little evidence when motion slows. Interaction can restore object state for subsequent propagation, yet promptable event methods merely address single windows. We formalize event-based Promptable Video Segmentation (ePVS), where prompts at arbitrary windows initialize, correct, or introduce objects and predictions. We present Event Memory-As-Prompt Segmentation (E-MAPS), which transfers a pretrained promptable segmenter to event streams and learns propagation and correction. Event-to-Token (E2T) aligns recurrent event features with pretrained representations while preserving prompt-conditioning priors. Memory-Aware Prompting (MAP) converts object-conditioned history into sparse prompts, allowing memory and user inputs to share one decoder pathway efficiently. We construct Event-View Masklets (EViM) from 206K aligned RGB-event pairs and 620K masks for two-stage representation transfer and native event-video learning, and establish three training-disjoint benchmarks. E-MAPS leads prompt-once and interactive ePVS across all three benchmarks while being more efficient. It further demonstrates strong performance on zero-shot object tracking benchmarks. Project page: https://github.com/adonaydem/emaps-wacv
