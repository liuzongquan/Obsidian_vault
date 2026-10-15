---
title: "Recognizing Dialogue Ambiguity via Candidate Set Visual Grounding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19723"
tags: ["CSVG", "候选集视觉定位", "对话歧义"]
---

# Recognizing Dialogue Ambiguity via Candidate Set Visual Grounding

提出候选集视觉定位任务CSVG与CandVG基准，评估候选集随对话轮次的变化，发现更强视觉定位能力不必然带来更好的CSVG表现。

[阅读原文](https://arxiv.org/abs/2610.19723)

## 内容

arXiv:2610.19723v1 Announce Type: new
Abstract: Interpreting an ambiguous utterance in real-world interactions often requires context beyond a single utterance. When the utterance refers to objects in a visual scene, it is necessary to maintain and update the set of plausible referents as context accumulates, without assuming that the available information identifies a unique object. However, prior work on interactive visual grounding, which localizes objects referred to by linguistic expressions, has focused on identifying a unique object once sufficient dialogue context becomes available. To address this gap, we propose Candidate Set Visual Grounding (CSVG), a task for estimating the set of objects consistent with the given dialogue context. We further introduce CandVG, a benchmark that evaluates how the candidate set changes across dialogue turns. Our evaluation of vision-language models shows that stronger visual grounding capability does not necessarily yield better CSVG performance. In particular, models have difficulty predicting the complete candidate set, owing to challenges in candidate generation and premature commitment to a small set of candidates in early turns. Nevertheless, we find that this limitation can be partially mitigated in the evaluated large-scale models using instructions designed for CSVG.
