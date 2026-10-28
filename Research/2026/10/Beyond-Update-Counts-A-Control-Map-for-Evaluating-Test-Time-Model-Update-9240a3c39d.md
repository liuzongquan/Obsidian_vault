---
title: "Beyond Update Counts: A Control Map for Evaluating Test-Time Model Updates"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36109"
tags: ["Control Map", "测试时更新", "评测框架"]
---

# Beyond Update Counts: A Control Map for Evaluating Test-Time Model Updates

提出记录每次作答前更新历史的Control Map评测框架，相同更新次数下不同调度准确率介于19.7%至34.2%。

[阅读原文](https://arxiv.org/abs/2610.36109)

## 内容

arXiv:2610.36109v1 Announce Type: cross
Abstract: Test-time updating lets a language model change persistent state after training---such as model weights, adapter parameters, or a memory module---before or while answering queries. Existing evaluations often compare systems using update count or frequency and performance measured immediately afterward. These summaries omit what is updated, where, when, and in what order. The same total can therefore hide an important difference: one system may answer after one update while another answers after two. We introduce the Control Map, an evaluation framework that records the committed updates preceding each scored answer and separately evaluates behavioral changes, immediate learning (acquisition), later recall (retention), preservation of unrelated behavior (locality), and performance in new settings. We prove when counts alone determine final state and show, under stated assumptions, how differences between pre-answer histories limit differences in average scores. Using ControlMap, our experiments reveal three insights. First, update scheduling matters: at a 760M-parameter checkpoint, 24 schedules with the same update count yield 19.7%--34.2% accuracy. Second, learning an edit does not guarantee that it lasts or remains contained: all six selected CounterFact LoRA settings learn the new information, while ROME retains edits at all 13 operating points but fails locality at each. Third, no editor performs best consistently across models, benchmarks, and tests. Evaluations should therefore report update histories and assess acquisition, retention, and locality separately.
