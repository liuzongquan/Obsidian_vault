---
title: "AI-Assisted Hypothesis Generation for Hospital Quality Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.20055"
tags: ["假设生成", "医院质量改进", "人类在环"]
---

# AI-Assisted Hypothesis Generation for Hospital Quality Improvement

把LLM指令、问题定义与验证流程当作可调超参，在医院质量改进中生成候选因素。

[阅读原文](https://arxiv.org/abs/2604.20055)

## 内容

arXiv:2604.20055v2 Announce Type: replace
Abstract: Hospital quality improvement (QI) programs generally proceed in two stages: (1) hypothesis generation, which identifies candidate factors that may improve care quality and efficiency, and (2) confirmatory analyses, which implement and evaluate QI initiatives targeting these factors. Although most research focuses on the confirmatory stage, hypothesis generation is equally important because it shapes where teams focus their effort. Currently, hypothesis generation depends on expert-driven, qualitative methods (e.g., Lean Healthcare tools) that can be anecdotal, hard to reproduce, time-consuming, and resource-intensive. Large language models (LLMs) could accelerate this process by analyzing clinical notes at scale, but existing AI tools can only scale up well-defined tasks, whereas hypothesis generation is a "fuzzy," exploratory, and iterative process. We propose treating not only LLM instructions but also the problem specification and validation process as tunable natural-language (hyper)parameters. Through a procedure we term "Human-AI Spec-Solution Co-Optimization," we iteratively elicit clinical experts' definitions and judgments while aligning the AI pipeline with their intended criteria. We retrospectively applied this framework at an urban safety-net hospital to length of stay and 30-day unplanned readmissions. The final pipelines screen patient charts for potential factors and filter for clinically relevant ones by self-rating, and these self-ratings achieved over 70% concordance with human experts (within one Likert point) on held-out encounters. When scaled up hospital-wide, the pipelines identified a superset of the candidate factors found in prior, primarily manual analyses. By providing auditable reasoning traces and quantifying factor prevalence, the pipelines support a more quantitative and reproducible way to prioritize factors for prospective QI interventions.
