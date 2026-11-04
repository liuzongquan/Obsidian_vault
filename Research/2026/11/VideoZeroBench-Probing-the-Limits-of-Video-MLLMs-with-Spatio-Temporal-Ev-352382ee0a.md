---
title: "VideoZeroBench: Probing the Limits of Video MLLMs with Spatio-Temporal Evidence Verification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.01569"
tags: ["VideoZeroBench", "长视频基准", "时空定位"]
---

# VideoZeroBench: Probing the Limits of Video MLLMs with Spatio-Temporal Evidence Verification

发布VideoZeroBench长视频基准，19个模型中联合答对且定位准确者不超1.8%。

[阅读原文](https://arxiv.org/abs/2604.01569)

## 内容

arXiv:2604.01569v3 Announce Type: replace
Abstract: Video multimodal large language models achieve strong results on existing benchmarks, but answer accuracy alone does not establish whether they can locate the evidence needed to answer a question. We introduce VideoZeroBench, a challenging long-video benchmark with manually annotated question-answer pairs spanning 13 video domains. Questions target fine-grained cues, fleeting events, and evidence distributed across multiple segments. Temporal intervals and key-frame boxes are annotated where applicable. All questions undergo two rounds of cross-verification for answer validity and evidence quality. Our five-level diagnostic protocol compares answering with and without evidence hints, then combines answer correctness with independently evaluated temporal and spatial grounding. Across 19 evaluated models, the best standard QA accuracy is 24.8% (Level-3), achieved by Gemini-3.7-Flash. No model exceeds 1.8% when correct answers and accurate spatio-temporal localization are jointly required (Level-5). Analyses of atomic abilities, evidence spans, input modalities, and thinking-with-videos inference further characterize where the evaluated systems struggle. These findings motivate more precise evidence search and localization for long-video question answering. Our code and data are publicly released.
