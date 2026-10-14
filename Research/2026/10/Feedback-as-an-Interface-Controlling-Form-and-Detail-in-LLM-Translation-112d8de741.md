---
title: "Feedback as an Interface: Controlling Form and Detail in LLM Translation Refinement"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.15661"
tags: ["翻译精修", "反馈形式", "xCOMET"]
---

# Feedback as an Interface: Controlling Form and Detail in LLM Translation Refinement

研究反馈呈现形式对LLM翻译精修的影响，低负荷反馈在全部42个方向优于高负荷反馈。

[阅读原文](https://arxiv.org/abs/2610.15661)

## 内容

arXiv:2610.15661v1 Announce Type: new
Abstract: Feedback presentation shapes how LLMs use evaluator judgments during translation refinement. We introduce a machine translation protocol that keeps the evaluator score, main issue, and recommendation fixed while varying feedback form and supporting detail. Across seven models and six translation directions, low-load feedback outperforms high-load feedback in all 42 translator-direction settings under xCOMET. On the 29,400-record rewriting subset, mean xCOMET scores multiplied by 100 are 83.30 for low-load feedback and 80.67 for high-load feedback; the full-matrix original-translation reference mean is 83.46. MetricX-24 supports the low-load advantage on a stratified subset. A no-feedback second pass yields a small improvement over the original translations, and direct evaluator prompting reproduces the low-load advantage without a separate rewriting stage. These results show that compact feedback limits the quality loss from evaluator-guided refinement in the evaluated high-resource MT settings.
