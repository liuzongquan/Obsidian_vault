---
title: "Explaining Process, Instrument and Data-Path Causes in Plain Language: Local Language Models That Use Detector Decisions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35247"
tags: ["本地小模型", "故障归因", "接地规则"]
---

# Explaining Process, Instrument and Data-Path Causes in Plain Language: Local Language Models That Use Detector Decisions

论文让确定性检测器做判断、本地小模型只做解释，六条机械接地规则在260起事件中通过率1296/1300。

[阅读原文](https://arxiv.org/abs/2611.35247)

## 内容

arXiv:2611.35247v1 Announce Type: new
Abstract: Language models can turn the terse output of telemetry detectors into explanations an operator reads in passing, but they can also name the wrong cause, quote a number that was never measured, or recommend an action that does not fit. We separate the roles: deterministic detectors decide whether a departing reading reflects a process change, an instrument fault or data-path corruption; a local language model only explains the decision; and six mechanical grounding rules - the stated cause must be the decided one, every number must occur in the evidence, the recommended check must belong to the cause - admit or reject each explanation, with a deterministic template as the fallback. The explainer reaches the model through Spring AI or LangChain4j beneath a reliability layer. On 260 incidents from a published triage benchmark, four local models (3 B-32 B parameters, Ollama on one GPU) produced explanations that passed the rules in 1,296 of 1,300 cases; the share that quoted a number from the evidence rose from 14% for a 3 B model to 65% for a 32 B model, at 0.23 s and 15 s median latency respectively. In the author's rating of 50 accepted explanations, 46 were faithful to the evidence; all four that were not came from one 7 B model, through both frameworks. Asked instead to attribute the cause themselves from the same evidence, the models were correct in 47-59% of incidents, and from the raw readings in 5-41%, against 90.0% for the detectors; given readings alone, two models answered instrument for nearly every incident. When the model server failed, every explanation fell back to the template within 10.3 s. The measurements support keeping the decision in the detectors and giving the model the wording.
