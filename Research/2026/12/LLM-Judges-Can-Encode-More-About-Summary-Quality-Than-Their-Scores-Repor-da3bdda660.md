---
title: "LLM Judges Can Encode More About Summary Quality Than Their Scores Report"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38282"
tags: ["LLM-as-judge", "稀疏自编码器", "摘要质量"]
---

# LLM Judges Can Encode More About Summary Quality Than Their Scores Report

用稀疏自编码器分析Gemma/Qwen评判器内部状态，发现探针比报告分数更贴合专家评分。

[阅读原文](https://arxiv.org/abs/2611.38282)

## 内容

arXiv:2611.38282v1 Announce Type: new
Abstract: LLM-as-a-judge systems are assessed mainly by how well their scores agree with human ratings. Instead of treating the judge as a black box, we ask what it represents internally when it applies an evaluation criterion. We use sparse autoencoders to examine the internal states of Gemma 3 and Qwen 3.5 while they score SummEval summaries, and isolate features that separate high- from low-scoring summaries. We find these features to be few, concentrated in later layers, and criterion-specific. We then fit probes on expert ratings, using a few dozen such features per probe. These probes are competitive with probes fit on the full hidden state, and usually agree with expert ratings better than the judge's reported scores. We conclude that the reported score can be a poorer indicator of summary quality than the judge's activations.
