---
title: "Leakage, Recall and the Limits of Temporal Holdouts: Auditing LLM Forecasts of Phase 3 Cancer Trial Completion"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37981"
tags: ["LLM预测", "数据泄漏", "临床试验"]
---

# Leakage, Recall and the Limits of Temporal Holdouts: Auditing LLM Forecasts of Phase 3 Cancer Trial Completion

审计四个LLM对675项III期肿瘤试验的预测，发现注册表入组比存在泄漏，模型能复述43-69%的NCT编号。

[阅读原文](https://arxiv.org/abs/2611.37981)

## 内容

arXiv:2611.37981v1 Announce Type: cross
Abstract: Large language models (LLMs) are increasingly proposed as forecasters of clinical-trial outcomes, but a high score on past trials can reflect outcome information in the input, or outcomes the model remembers, rather than an understanding of the trial design. We audit both on 675 Phase 3 cancer trials from ClinicalTrials.gov, scoring four LLMs (Claude Opus 5.5, GPT-5.5, Gemini 3.6 Flash and DeepSeek V4.1 Flash) zero-shot on identical prompts, and we release every reply. First, the registry leaks the outcome: a stopped trial's recorded enrolment counts only the patients enrolled before it stopped. Using registry version histories, we show that the ratio of actual to planned enrolment alone ranks trials at an AUC of 0.755, above a gradient-boosted tree on all fields (0.716). Second, the models know the trials. From design fields alone they return the exact NCT identifier for 43-69% of trials, and a prompt with only the identifier and title comes within 0.016 AUC of the full record without enrolment. A holdout stratified by when results were posted therefore cannot test memorisation, even with a non-LLM control. Third, skill survives but shrinks. On 136 trials resolved after GPT-5.5's December 2025 training cutoff, AUC falls to 0.57-0.72. Claude's lead over GPT-5.5 is smallest on trials only Claude could have seen and largest on trials neither could have seen, the opposite of what memorisation predicts, and two comparisons with Gemini point the same way, less precisely. Calibration varies widely: DeepSeek answers 0 or 100 for 85% of trials and scores worse than the base rate. We recommend auditing every input against registry histories, probing recognition directly, and reporting skill on outcomes dated after each model's training cutoff.
