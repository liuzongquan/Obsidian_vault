---
title: "Frozen Scenes, Shifting Winners: Configuration Fragility in Text-to-3D Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.00447"
tags: ["文生3D", "评测脆弱性", "配置方差"]
---

# Frozen Scenes, Shifting Winners: Configuration Fragility in Text-to-3D Evaluation

审计文生3D渲染评测配置脆弱性，19个对齐评估器均会因配置改变赢家。

[阅读原文](https://arxiv.org/abs/2610.00447)

## 内容

arXiv:2610.00447v2 Announce Type: replace
Abstract: Can a text-to-3D leaderboard change when every generated scene stays fixed? We audit this question for rendered-image evaluation, where camera settings and caption wording become part of the measurement protocol. Across 300 frozen scenes from six generators, we vary eight render and caption factors for 19 alignment evaluators plus one perceptual-quality control, then test four targeted scene degradations. Peak configuration variance exceeds between-generator variance for 19/19 alignment evaluators, with prompt-bootstrap lower bounds above 1 for 19/19. Rankings are more stable than scores, yet 18/19 evaluators change their point-estimate winner under some configuration. Pairwise protocol margin envelopes show which comparisons keep their direction across the tested settings. Selected pairs have opposite pointwise intervals, but no reversal survives simultaneous inference over the full search. Thus the observed winner changes are descriptive, not confirmed changes in generator superiority. Sensitivity remains separate: no evaluator exceeds 71% tie-adjusted directional discrimination on layout scrambling, and a preregistered blinded human study classifies part of the configuration variance as metric artifact. The audit separates score stability, decision uncertainty, and targeted sensitivity, and recommends reporting (generator, score, card ID) with protocol-dependent comparisons and selection-aware uncertainty.
