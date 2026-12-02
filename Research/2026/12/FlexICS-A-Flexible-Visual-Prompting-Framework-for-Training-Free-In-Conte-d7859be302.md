---
title: "FlexICS: A Flexible Visual Prompting Framework for Training-Free In-Context Segmentation with DINOv3"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01469"
tags: ["FlexICS", "上下文分割", "DINOv3"]
---

# FlexICS: A Flexible Visual Prompting Framework for Training-Free In-Context Segmentation with DINOv3

提出免训练方法FlexICS，用单个冻结DINOv3骨干支持多样视觉提示的上下文分割，一类实验中推理速度比INSID3等快9-22倍。

[阅读原文](https://arxiv.org/abs/2612.01469)

## 内容

arXiv:2612.01469v1 Announce Type: new
Abstract: In-context segmentation uses annotated reference examples to specify target concepts in new images. Existing approaches either support flexible visual prompts through segmentation-trained models but rely on learned segmentation priors, or use frozen visual representations for training-free inference but often handle only specific prompts or require auxiliary segmentation models. We introduce FlexICS, a training-free method that supports diverse prompts with a single frozen DINOv3 backbone. FlexICS converts reference annotations into foreground-background evidence and transfers target concepts through direct discriminative inference, without segmentation-specific training or auxiliary models. One-shot experiments across semantic, part, and personalized segmentation establish new state-of-the-art results on diverse datasets and prompts, while achieving approximately 9-22$\times$ faster inference than INSID3 and FoRIS in the DINOv3-B.
