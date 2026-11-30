---
title: "DoubtBench: Does Self-Doubt Help Language Models---or Just Make Them Check?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37318"
tags: ["DoubtBench", "自我怀疑提示", "元认知"]
---

# DoubtBench: Does Self-Doubt Help Language Models---or Just Make Them Check?

DoubtBench以配对设计分离自我怀疑措辞与直接复查的效果，42万余次响应中条件怀疑效应在-1.43至+2.59个百分点间波动，不具普适性。

[阅读原文](https://arxiv.org/abs/2611.37318)

## 内容

arXiv:2611.37318v1 Announce Type: new
Abstract: Prompts labeled ``emotional'' or ``metacognitive'' often mix self-doubt language with ordinary directives such as checking an answer or showing work. A performance change under such a compound prompt therefore does not isolate the cause. We introduce DoubtBench, a paired benchmark for attributing these effects. It contains 6,400 procedurally generated latent tasks spanning eight families and 33 types. Every task is evaluated under a paired \(2\times 2\) design over self-doubt wording and direct checking, plus a checking-plus-concision control, crossed with two task contexts, yielding ten paired responses per model--task pair. This isolates the effects of self-doubt-only wording, direct checking, their combination, concision, and existing requests for visible intermediate reasoning. The primary endpoint is the Conditional Doubt Effect (CDE)---the incremental accuracy change from adding self-doubt wording after direct checking is already present---together with a scorecard of competence, checking gain, context modulation, and robustness. Across 423,600 responses from six checkpoints, four foundation families, four seeds, and held-out surface forms, CDE ranges from \(-1.43\) to \(+2.59\) percentage points (three positive, three negative). Four of six checkpoints show positive incremental CDE under minimal requests, but only two do when intermediate reasoning is already requested. Thus, under the operationalization studied here, self-doubt wording is not a portable correction policy: its incremental effect beyond direct checking varies across checkpoints, task families, and existing instructions.
