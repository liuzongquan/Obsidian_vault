---
title: "CrossPanel: Exposing the Answer-Evidence Gap in Scientific Figure Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28641"
tags: ["CrossPanel", "科学图表", "答案-证据差距"]
---

# CrossPanel: Exposing the Answer-Evidence Gap in Scientific Figure Understanding

构建2650题CrossPanel基准，15个VLM中8.42%-56.64%正确回答含事实错误。

[阅读原文](https://arxiv.org/abs/2611.28641)

## 内容

arXiv:2611.28641v1 Announce Type: new
Abstract: A correct answer to a scientific-figure question can conceal an incorrect account of the experiment. Reading evidence across panels requires keeping each observation attached to the object and conditions that give it meaning. We introduce CrossPanel, a benchmark of 2,650 human-reviewed questions that exposes this answer-evidence gap. Its tasks combine parallel observations or follow dependent queries, while a response audit separates object selection, experimental conditions, cross-panel binding, and local readout. Across 15 vision-language models on 251 diagnostic questions, 8.42%-56.64% of correct answers contain explicit factual errors. The audit distinguishes coherent readings of the wrong target from incorrect readings of the right one. Controlled interventions then test how these failures can be repaired: verified object-condition hints, which withhold the requested measurement, raise Qwen3.5-35B-A3B's target-query success by 22.81 percentage points on 57 questions, while additional image tiles alone yield little improvement. Other models benefit most from combining both forms of assistance. These findings identify experimental attribution as a distinct requirement alongside local perception, and make both measurable beyond final-answer accuracy.
