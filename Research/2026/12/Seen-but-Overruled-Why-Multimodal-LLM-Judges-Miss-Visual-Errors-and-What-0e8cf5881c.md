---
title: "Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03224"
tags: ["多模态评判", "CrossExam", "视觉错误"]
---

# Seen but Overruled: Why Multimodal LLM Judges Miss Visual Errors and What Repairs Them

论文构建CrossExam基准发现11个开源与4个闭源多模态评判模型误判率达37-84%，并证明重读内部状态可修复视觉证据被偏好压制的问题。

[阅读原文](https://arxiv.org/abs/2612.03224)

## 内容

arXiv:2612.03224v1 Announce Type: cross
Abstract: Multimodal LLM judges score model outputs and supply training rewards, yet they often reward fluent responses that contradict the image. Is such a judge blind to the contradiction, or does it see it and rule against it anyway? We answer in three steps. Measure: CrossExam, 5,713 quadruples, crosses two paired images with two responses, each true of exactly one image, so that a correct verdict must follow the image and a judge's scores split into visual evidence and a preference for one response; eleven open judges and four closed judges behind APIs each misjudge 37-84% of the quadruples, and in most of these the evidence has the right sign but a preference matches or outweighs it. Explain: in every open judge a linear read-out of the hidden state ranks the quadruples correctly more often than the judge's own verdict, by 6 to 41 points, and activation patching traces the image to the verdict: the claim tokens read it at mid-depth, ten attention heads carry it on, and late MLPs write it into the score together with the response preference that outweighs it. Repair: under one pointwise protocol, making the judge look harder, amplifying this route and reinforcement-learning debiasing do not repair it; re-reading its own state does. Fused with the score, a read-out fitted on the benchmark's counterfactual labels improves all six judges tested by 5.5 to 29.1 points (4.3 to 27.1 when ties are not counted as errors) and transfers to natural errors, and the same signal supports abstention with a risk guarantee in distribution.
