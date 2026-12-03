---
title: "NEON: Procedural Error Detection as Requirement Verification against Normal Executions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03894"
tags: ["NEON", "流程错误检测", "需求验证"]
---

# NEON: Procedural Error Detection as Requirement Verification against Normal Executions

NEON把流程错误检测转为对正常执行的需求验证，EgoPER帧级AUC提升9.0点且无需错误标注。

[阅读原文](https://arxiv.org/abs/2612.03894)

## 内容

arXiv:2612.03894v1 Announce Type: new
Abstract: Procedural error detection localizes the errors a person makes while carrying out a procedure, and is typically learned from error-free videos only. Existing detectors use these normal videos as an appearance to match, a structure to check against, or a source of questions for a vision-language model (VLM), but not as a reference for how each condition is met. We present NEON, which verifies each requirement of a procedure against normal executions. It aligns a video to the task graph only to locate each requirement and ranks the observation there among the values of normal videos for the same requirement. Unassigned frames, step order, step durations, and VLM answers thus share one scale and yield a single score, whose threshold needs no error label. On four benchmarks, NEON achieves the highest frame-level AUC, improving the previous best by 9.0 points on EgoPER. Replacing this comparison with fixed rules lowers AUC on the same evidence, and the verification improves existing detectors without retraining.
