---
title: "Rubricon: Automated Rubric Generation and Refinement for LLM Evaluation and Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38220"
tags: ["Rubricon", "评分量规", "LLM评估"]
---

# Rubricon: Automated Rubric Generation and Refinement for LLM Evaluation and Training

Rubricon自动生成并精炼评分量规，在五个基准上比最佳合成方法更贴近专家量规，并提升HealthBench后训练效果。

[阅读原文](https://arxiv.org/abs/2610.38220)

## 内容

arXiv:2610.38220v1 Announce Type: new
Abstract: Rubrics enable reward assignment on tasks without verifiable answers, but are expensive to manually produce from scratch. We present Rubricon, a pipeline that generates discriminative rubrics without requiring human preference labels, rubric annotation, or generator-model training. Using any LLM, Rubricon samples multiple rubrics, selects the most discriminative candidate, adds criteria to capture overlooked requirements or response flaws, and prunes criteria that are misaligned or shallow. Alongside LLM self-critique and test-time scaling, Rubricon uses observed criterion pass rates on example model responses to guide refinement. Across five professional, consumer, clinical, and general-use LLM benchmarks, Rubricon produces rubrics whose scores of frontier LLM responses exhibit 9% greater alignment with labor-intensive expert-authored rubrics, compared to the best alternative synthetic rubric generation method among RRD, QSRG, OpenRubrics, and agentic generation via harnesses like Codex. On HealthBench, post-training a Qwen3.5-9B model with Rubricon rubrics yields 4.5% better performance than training with rubrics from the strongest alternative synthetic rubric generator, RRD.
