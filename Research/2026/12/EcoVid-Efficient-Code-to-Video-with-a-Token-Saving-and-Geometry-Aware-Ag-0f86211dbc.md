---
title: "EcoVid: Efficient Code to Video with a Token-Saving and Geometry-Aware Agent Harness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40472"
tags: ["EcoVid", "代码生成视频", "token降84%"]
---

# EcoVid: Efficient Code to Video with a Token-Saving and Geometry-Aware Agent Harness

提出EcoVid，用符号TTS绑定、几何反馈和缓存管理生成讲解视频，token降84%、成本降57%。

[阅读原文](https://arxiv.org/abs/2611.40472)

## 内容

arXiv:2611.40472v1 Announce Type: new
Abstract: Generating narrated explainer videos by writing executable animation code yields sharp typography, crisp vector diagrams, and exact mathematical visuals, yet existing declarative pipelines and native VLM agents remain slow, costly, and prone to spatial layout collisions and audio-visual drift. Analyzing multi-turn agent trajectories reveals that over two-thirds of model turns and token expenditure are consumed by mechanical bookkeeping---manual frame-offset arithmetic, pixel-level screenshot inspection, and uncached history replay---rather than high-level visual design. We propose EcoVid (Efficient code-to-Video), a carrier-agnostic, token-saving, and geometry-aware agent harness that offloads this mechanical bookkeeping to three deterministic runtime mechanisms. First, Symbolic TTS Timing Binding schedules visual transitions against symbolic sentence anchors in code and binds them to measured speech intervals at runtime, eliminating cumulative timing drift across variable speaking rates. Second, Geometry-Aware Feedback inspects the structured scene layout to deterministically flag bounding-box overlaps, shape occlusions, canvas overflows, and low contrast at zero vision-token cost, routing spatial residuals into a fast text-only repair loop before rendering video pixels. Third, Cache-Aware Context Management compacts multi-turn repair history only at discrete epoch boundaries, keeping the leading prompt prefix byte-identical across consecutive turns to maximize prefix KV-cache reuse while bounding context growth. Evaluated across a 60-topic bilingual benchmark spanning Remotion, HyperFrames, and Manim, EcoVid cuts token usage by 84% and API cost by 57%, reduces layout defects to 2.8%, and keeps animations tightly synchronized with spoken narration.
