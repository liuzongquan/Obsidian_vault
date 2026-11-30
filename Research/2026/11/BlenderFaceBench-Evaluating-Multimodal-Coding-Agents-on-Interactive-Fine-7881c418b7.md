---
title: "BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36353"
tags: ["BlenderFaceBench", "3D头部重建", "多模态Agent"]
---

# BlenderFaceBench: Evaluating Multimodal Coding Agents on Interactive Fine-Grained 3D Head Reconstruction

论文推出BlenderFaceBench，让多模态编码Agent写Blender代码做精细3D头部重建，最强配置仅把严格F-score从0.229提到0.321。

[阅读原文](https://arxiv.org/abs/2611.36353)

## 内容

arXiv:2611.36353v1 Announce Type: new
Abstract: We introduce BlenderFaceBench, an interactive benchmark for evaluating the fine-grained 3D geometry reconstruction capabilities of multimodal coding agents. The benchmark contains 130 canonicalized heads across four data domains: ICT, FaceScape public, FLAME, and MPFB. Given a single frontal orthographic clay render, each task requires an agent to reconstruct a specific target head by writing Blender python code and inspecting multiview previews of its own output. This task requires agents to distinguish subtle craniofacial and facial-feature differences and translate visual judgments into continuous, executable geometric modifications. We provide mean-face and empty-scene initializations and evaluate improvements in target matching through offline replay of self-contained scripts. Across more than 2,100 containerized trials, we compare 10 configurations of 8 models and 4 harnesses. The strongest configuration, GPT-6 Astra (high), improves the strict F-score from the mean-face initialization of 0.229 to 0.321, leaving a substantial gap to a perfect score. On the same 20 ICT samples, only 3 of the 200 empty-scene runs across the 10 model configurations, each limited to 60 minutes, outperform the in-domain random-individual reference, revealing a capability gap in current models. Further analysis reveals distinct effects of initialization priors, reasoning effort, and local structural quality. Using face reconstruction as a testbed, BlenderFaceBench provides a reproducible platform for studying and improving target-driven, fine-grained 3D reconstruction by multimodal coding agents, laying a foundation for the next generation of multimodal coding agents with stronger geometric perception and coding capabilities.
