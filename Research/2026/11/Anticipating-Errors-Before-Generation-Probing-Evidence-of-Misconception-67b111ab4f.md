---
title: "Anticipating Errors Before Generation: Probing Evidence of Misconception Representations in Frozen LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36632"
tags: ["误解表征", "线性探针", "数学错误"]
---

# Anticipating Errors Before Generation: Probing Evidence of Misconception Representations in Frozen LLMs

用线性探针在六个冻结LLM隐藏态中探测学生数学误解类别，发现仅读题干即可解码，且误解信息出现早于选项正确性。

[阅读原文](https://arxiv.org/abs/2611.36632)

## 内容

arXiv:2611.36632v1 Announce Type: new
Abstract: We probe the residual hidden states of six frozen autoregressive LLMs (2B to 9B parameters) for information about student math misconceptions. On 23 misconception categories from the Eedi benchmark, linear probes reach 40.96%-46.52% multiclass accuracy (macro-$F\_1$ 0.330-0.389), against a uniform-chance macro-$F\_1$ of 0.043 and a majority-class accuracy of 9.6%. Probing the question stem alone, before any answer option is shown, gives comparable decodability (39.66%-44.63% accuracy), which is consistent with models encoding likely errors while reading the stem. Across layers, misconception information becomes decodable earlier (relative depth 0.28-0.53) than binary option correctness (0.57-0.96), an ordering that holds in all six models for emergence thresholds of 60-80% of peak. Non-linear MLP probes do not outperform linear ones, suggesting this information is linearly accessible. Applying the same pipeline to question-level concept labels from ConceptKT/MathQA, we find concepts decodable at macro-$F\_1$ 0.729-0.763 (chance 0.04), more so from the stem alone, and once again observed earlier in depth than option correctness. Our evidence is representational: probing shows that the information is present, not that models use it. Code and data splits are available at https://github.com/vivekhruday05/misconception-probes.
