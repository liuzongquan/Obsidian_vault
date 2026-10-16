---
title: "EVA-Cap: Optimizing Audiovisual Video Captioning via Event-Centric Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22186"
tags: ["EVA-Cap", "视听视频描述", "事件对齐"]
---

# EVA-Cap: Optimizing Audiovisual Video Captioning via Event-Centric Alignment

提出EVA-Cap，将字幕分解为原子视听事件并用GRPO优化事件级对齐，ChronusAV提升9.0%。

[阅读原文](https://arxiv.org/abs/2610.22186)

## 内容

arXiv:2610.22186v1 Announce Type: cross
Abstract: Recent advances in Omni Language Models (OLMs) provide a unified solution for audiovisual video captioning. Nevertheless, existing approaches predominantly treat captioning as an unstructured text generation process, neglecting the inherent semantic structure of videos and leading to suboptimal fine-grained audiovisual alignment. To bridge this gap, we propose EVA-Cap, a novel framework that decomposes captions into atomic audiovisual events and transforms unstructured text supervision into event-centric alignment. We train EVA-Cap via Supervised Fine-Tuning (SFT) and Group Relative Policy Optimization (GRPO) on a self-curated dataset, EVA-Data, which is built with event-centric quality control. During the GRPO phase, the model is explicitly optimized against three event-centric alignment targets: global event completeness, intra-event attribution, and inter-event synchronization. Extensive experiments demonstrate that EVA-Cap significantly outperforms existing methods in event-centric evaluation (e.g., +9.0% average gain on ChronusAV), while achieving competitive performance on general audiovisual captioning benchmarks (e.g., +3.3% on WorldSense).
