---
title: "MedResearch: A Screening-Guided Agent for Medical Deep Research"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01212"
tags: ["MedResearch", "医学深度研究", "Screen-to-Steer"]
---

# MedResearch: A Screening-Guided Agent for Medical Deep Research

提出免训练医学深研智能体MedResearch，以筛选判断引导检索与保留；在MetaSyn和CLEF上提高证据召回与F1。

[阅读原文](https://arxiv.org/abs/2612.01212)

## 内容

arXiv:2612.01212v1 Announce Type: new
Abstract: Medical deep research collects evidence that meets predefined eligibility criteria and synthesizes it into reports to support medical decision-making. A well-supported report, however, does not ensure comprehensive coverage of eligible evidence. Task-trained methods require additional supervision, while training-free methods reuse existing models but often use screening mainly to select sources rather than guide subsequent actions. Acting on screening judgments poses two challenges: exclusions may be incorrect, and the amount of undiscovered eligible evidence is unknown. To face these challenges, we introduce MedResearch, a training-free agent built around Screen-to-Steer: screening judgments guide both evidence retention and subsequent agent actions. Its Protocol Reader reassesses first-pass exclusions with additional text from the same source; Eligibility Memory preserves the resulting judgments and search progress; and the Search Controller uses this state to direct further retrieval, trigger one-shot recovery, or stop. The retained evidence is then synthesized into a structured research report, with all model weights kept frozen throughout execution. Experiments on MetaSyn and CLEF show higher evidence-selection recall and F1 than the evaluated RAG and deep research baselines, alongside consistent gains in conclusion-direction alignment and expert-assessed synthesis quality. Ablations and evidence-flow analysis further highlight the complementary roles of reassessment, memory, and action control in collecting and retaining evidence for synthesis. Code is available at https://github.com/Pureeeee/MedResearch.
