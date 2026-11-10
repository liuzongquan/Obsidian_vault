---
title: "Flex-DDCM: Zero-Shot Task-Oriented Image Compression via Diffusion Trajectory Guidance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11427"
tags: ["Flex-DDCM", "零样本压缩", "扩散轨迹"]
---

# Flex-DDCM: Zero-Shot Task-Oriented Image Compression via Diffusion Trajectory Guidance

提出面向任务的零样本图像压缩框架，通过扩散轨迹引导灵活权衡保真度与下游任务性能。

[阅读原文](https://arxiv.org/abs/2611.11427)

## 内容

arXiv:2611.11427v1 Announce Type: new
Abstract: Recent zero-shot image compression methods exploit the powerful priors of pretrained diffusion models to produce perceptually pleasing reconstructions without compression-specific training. However, image compression serves not only human viewing but also machine analysis, while existing zero-shot codecs have limited flexibility in meeting the diverse reconstruction requirements of these applications. In this paper, we propose Flex-DDCM, a framework for zero-shot task-oriented image compression via diffusion trajectory guidance. Building on Turbo-DDCM, we adapt the coded diffusion trajectory through task-guided noise selection, embedding the effects of task guidance into the compressed representation. Guidance terms can be applied individually or combined, with timestep-dependent strengths controlling their influence throughout denoising. This design enables task adaptation without introducing additional decoding complexity. Experiments demonstrate flexible trade-offs among pixel fidelity, perceptual quality, and downstream task performance, with competitive performance against trained task-oriented codecs and faster decoding than Diff-ICMH.
