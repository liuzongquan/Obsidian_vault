---
title: "The Distillation Game: Adaptive Evaluations & Efficient Defenses"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.22737"
tags: ["蒸馏攻击", "PoE防御", "自适应评估"]
---

# The Distillation Game: Adaptive Evaluations & Efficient Defenses

以极小极大博弈研究蒸馏攻防，提出仅前向的PoE防御，并揭示GSM8K与MATH上被动与自适应评估的巨大差距。

[阅读原文](https://arxiv.org/abs/2605.22737)

## 内容

arXiv:2605.22737v4 Announce Type: replace-cross
Abstract: Distillation attacks create a deployment trade-off for model providers: the same outputs that make a model more useful can also make it easier to imitate. We study this trade-off through a minimax game between a utility-constrained teacher and an adaptive student. Our framework yields tractable one-sided response rules: an adaptive evaluation rule in which the student reweights high-value examples, and a teacher-side defense template that suppresses outputs most useful for distillation. From a cheap proxy for example value, we derive Product-of-Experts (PoE), a simple forward-pass-only defense that combines the teacher with a proxy student during generation. Empirically, adaptive evaluation reveals a large passive--adaptive gap: on state-of-the-art defenses, adaptive students recover substantially more capability than passive evaluation suggests on GSM8K and MATH. Under this stronger evaluation, the apparent robustness gap between expensive defenses and PoE narrows considerably, while PoE remains substantially cheaper and preserves higher-quality reasoning traces. Overall, our results suggest that strong distillation remains difficult to stop, and that progress on antidistillation should be judged against adaptive students rather than passive ones. Our code is available at: https://github.com/ysfalh/distillation-game.
