---
title: "SD-Track: Sparse-to-Dense Amodal Fusion for Question-Guided Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40386"
tags: ["SD-Track", "amodal跟踪", "HOTA 66.37"]
---

# SD-Track: Sparse-to-Dense Amodal Fusion for Question-Guided Tracking

提出SD-Track，融合MLLM稀疏预测与SAM3稠密跟踪做amodal跟踪，ECCV挑战赛HOTA 66.37夺冠。

[阅读原文](https://arxiv.org/abs/2611.40386)

## 内容

arXiv:2611.40386v1 Announce Type: new
Abstract: Spatio-temporal video grounding (STVG) localizes objects in space and time from natural language queries, including direct descriptions and questions that require reasoning over video events. While recent zero-shot approaches use multimodal large language models (MLLMs) to guide visual tracking, trackers that propagate visible masks can underestimate an object's full extent under occlusion. We introduce SD-Track, a framework for amodal tracking that fuses sparse MLLM predictions with dense visual tracks. An MLLM identifies the queried objects and creates a shared tracking plan with instance identities, visibility intervals, and initial bounding boxes at reference frames. The plan guides a visual tracker to generate dense trajectories and the MLLM to estimate each object's full extent (amodal) at sparse frames. Our fusion combines SAM3's consistent tracking with Gemini's full extent estimation. It interpolates coordinate corrections from spatially consistent box pairs along dense tracks to account for occluded regions. SD-Track formed the basis of our winning solution in the Grounded VideoQA track of the Fourth Perception Test Challenge at ECCV 2026, where our team achieved first place with a HOTA score of 66.37. SD-Track achieves test-phase HOTA scores of 66.20 on Perception Test Grounded VideoQA and 13.31 on SVAG-Bench, outperforming the compared methods in HOTA. VidSTG results also show substantial improvements over the compared methods. Code and reproduction materials are available at https://github.com/BananaBats/2026-ECCV-Grounded-VQA.
