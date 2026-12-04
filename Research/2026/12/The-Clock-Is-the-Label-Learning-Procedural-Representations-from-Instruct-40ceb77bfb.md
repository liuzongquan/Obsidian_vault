---
title: "The Clock Is the Label: Learning Procedural Representations from Instructional Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04679"
tags: ["ORDER", "程序理解", "EgoPER"]
---

# The Clock Is the Label: Learning Procedural Representations from Instructional Video

用视频内相对时间作为免费监督后训练视觉编码器，EgoPER步骤检索mAP由43.7升至64.1。

[阅读原文](https://arxiv.org/abs/2612.04679)

## 内容

arXiv:2612.04679v1 Announce Type: new
Abstract: Understanding a procedure requires visual representations that distinguish its stages and relate corresponding moments across executions that differ in scene, objects, tools, and pace. We ask whether relative time within a video provides enough supervision to post-train pretrained visual encoders for procedural understanding, without naming or annotating the steps. Our premise is that different executions of a task follow approximately similar progressions, so normalized temporal position is a noisy but free proxy for which moments correspond. Building on prior uses of time in timestamp prediction and video alignment, we introduce ORDER, which divides each video into temporal bins, samples one window per bin, and uses its relative position as the training target. This construction supports three variants, which classify the temporal bin of each window, predict its position, or rank feature similarities by temporal distance. Post-training requires no step vocabulary, step labels, or temporal boundaries. All three variants improve zero-shot step and next-step retrieval on EgoPER, CrossTask, and COIN, raising EgoPER step-retrieval mAP from 43.7 to as much as 64.1, while shuffling the targets drops it to 25.9, below the frozen backbone. Without step names or narrations, ORDER comes close to semantic keystep supervision on the same backbone and training videos, on a benchmark designed to evaluate that supervision. The post-trained features also improve online action segmentation and zero-shot plan selection, and transfer to furniture assembly, a domain absent from training.
