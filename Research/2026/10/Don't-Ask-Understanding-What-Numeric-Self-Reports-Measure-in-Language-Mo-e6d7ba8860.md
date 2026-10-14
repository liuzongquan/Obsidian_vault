---
title: "Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.18893"
tags: ["数值自报告", "情感探针", "可解释性"]
---

# Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models

研究LLM数值自我报告与内部情感探针的关系，发现评级问题会改变被测状态。

[阅读原文](https://arxiv.org/abs/2603.18893)

## 内容

arXiv:2603.18893v3 Announce Type: replace
Abstract: Language models are often asked to rate their internal states with a number, but it is unclear how reliable this measure is. We train probes for four affective concepts (wellbeing, interest, focus and impulsivity) in eight instruction-tuned models to track these states over multi-turn conversations. We compare each probe's score with a numeric self-report of the same state, elicited at every turn. We find that rating questions displace the probed state, and that the rating is only weakly coupled with the probe score before the question but tracks the post-question probe much more strongly. Steering experiments suggest that models use the affective directions to inform ratings, but that relationship is not specific: ratings are associated with other concepts' probes as much as with their own, and change little when the question is about the user. Finally, neither the pre-question coupling nor concept specificity improves with scale (1B-27B). We warn about the effect a question can have on the internal states one is asking about, and caution against numeric self-report as a reliable measure of those states.
