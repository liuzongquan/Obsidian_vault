---
title: "Get the Next Moment Right: Short-Term Event Planning for Physically Plausible Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32337"
tags: ["STEP", "视频生成", "物理合理性"]
---

# Get the Next Moment Right: Short-Term Event Planning for Physically Plausible Video Generation

STEP免训练闭环地逐短片段规划物理事件并验证，提升三种冻结生成器的物理合理性。

[阅读原文](https://arxiv.org/abs/2611.32337)

## 内容

arXiv:2611.32337v1 Announce Type: new
Abstract: Video generation models synthesize realistic imagery yet still struggle to produce physically plausible evolution. Existing methods guide generation with a motion trajectory predicted for the entire clip in advance, so prediction errors accumulate and degrade later frames. We propose STEP(Short-Term Event Planning), a training-free closed-loop framework that guides generation one short clip at a time. Each round consists of four steps: grounding measures the scene state from the latest frames, event planning predicts the next physical event and renders it into a control clip, latent-guided generation produces the next short clip under this control, and verification checks whether the event occurs and resamples the clip if it does not. Because each round is grounded in the frames actually generated, control relies only on reliable short-range predictions. STEP improves the physical plausibility of three frozen generators on Physics-IQ Verified and PhyGenBench, and can be applied to new generators without training.
