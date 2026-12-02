---
title: "Measuring Argument Salience in LLM Responses"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39363"
tags: ["论证显著性", "LLM倾向", "评测框架"]
---

# Measuring Argument Salience in LLM Responses

提出衡量LLM回答中论点显著性的三视角框架，发现被测模型多呈社会自由、经济左倾倾向。

[阅读原文](https://arxiv.org/abs/2611.39363)

## 内容

arXiv:2611.39363v2 Announce Type: replace
Abstract: LLM responses to contested questions differ in editorial emphasis. A response can cover multiple viewpoints and be factually correct, and still be imbalanced through how much space each argument receives, where it appears, or how it is framed. We refer to this distribution of emphasis across arguments as argument salience. Existing evaluations measure which viewpoints a response includes or which stance it takes, but not argument salience. We introduce a measurement framework with three salience lenses (coverage, priority, elaboration) and two further cues (position and assertion asymmetry), using a balanced argument taxonomy as reference. We apply the framework to eight open- and closed-weight LLMs across twenty-eight contested topics and six length conditions, interpreting the resulting salience patterns along social (libertarian/authoritarian) and economic (left/right) political axes. We find that salience is not politically neutral. Every model we tested leans libertarian socially and left economically under all three lenses. Position and assertion asymmetry mostly point in the same direction. These results extend prior findings on LLM political leaning from stances on questionnaire statements to argument salience in open-ended generation. We release our code, prompts, model responses, and annotations.
