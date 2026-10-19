---
title: "Self- and Other-Labels Induce Bidirectional Bias in LLM Judges"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.18091"
tags: ["LLM评审", "自我偏好", "双向偏差"]
---

# Self- and Other-Labels Induce Bidirectional Bias in LLM Judges

用无风格指纹的叙事约束选择任务发现，仅凭自我/他者标签即可双向改变LLM评审打分，作者归属是独立偏差来源。

[阅读原文](https://arxiv.org/abs/2608.18091)

## 内容

arXiv:2608.18091v3 Announce Type: replace
Abstract: As LLM-as-a-judge becomes increasingly widespread, self-preference -- the tendency of a judge to favor its own outputs -- raises growing concerns about evaluation reliability. However, this bias has been studied predominantly on generated text, where stylistic features and response quality are inevitably conflated. As a result, existing measurements cannot separate genuine self-preference from these confounds. We address this limitation by changing the object of evaluation: instead of judging generated text, ten LLMs assess sets of narrative constraints selected from a shared pool, which carry no stylistic fingerprint yet retain a recoverable model-specific signature. Two experiments on this task yield complementary findings. Under blind evaluation, self-preference disappears, with a small effect remaining in the opposite direction once selection quality and judge severity are controlled. Under matched quality, however, self- and other-labels alone -- without naming any model -- shift scores bidirectionally. LLM judges inflate scores for self-labeled selections and deflate those for other-labeled ones regardless of the selection's actual source. We make two contributions: 1) authorship attribution is a distinct driver of evaluation bias, and 2) ground-truth-free tasks can serve as controlled instruments for studying LLM judge behavior.
