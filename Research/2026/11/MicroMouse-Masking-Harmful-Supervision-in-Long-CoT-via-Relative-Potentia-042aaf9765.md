---
title: "MicroMouse: Masking Harmful Supervision in Long CoT via Relative Potential"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02710"
tags: ["MicroMouse", "长CoT", "SFT"]
---

# MicroMouse: Masking Harmful Supervision in Long CoT via Relative Potential

用相对势能识别长思维链中的有害监督并掩码，贪心准确率相对提升5.5%、输出长度降8.8%。

[阅读原文](https://arxiv.org/abs/2611.02710)

## 内容

arXiv:2611.02710v1 Announce Type: new
Abstract: Even successful long CoTs may contain harmful supervision, motivating the need for methods that can automatically identify and mask such signals during SFT. Inspired by the MicroMouse maze-solving process, we view a long CoT as a search trajectory from the input problem toward the target answer. This perspective motivates maintaining a goal-relative measure, analogous to a MicroMouse's spatial coordinates, to quantify how close the current reasoning state is to the target answer. Building on this perspective, we propose MicroMouse, an automated selective-SFT framework for masking harmful supervision in long CoTs. In MicroMouse we introduce a Relative Potential (REP) to measure how closely each reasoning state supports the gold answer. Unlike the perplexity of the gold answer alone, REP measures relative support by contrasting the gold answer with a matched foil. This contrast cancels likelihood variations shared by the pair, yielding a more stable signal of progress toward the target answer. By tracking the REP trajectory, MicroMouse identifies consecutive potential decreases as erroneous exploration and post-peak reasoning as redundant wandering, and masks these harmful supervision during SFT. Extensive experiments across multiple student model scales and reasoning benchmarks show that MicroMouse consistently outperforms Full-CoT SFT and existing selective-SFT baselines, yielding average relative gains of 5.5% in greedy accuracy and 2.6% in Pass@1 relative to Full-CoT SFT. Meanwhile, MicroMouse improves reasoning efficiency by reducing average output length by 8.8%, while identifying harmful supervision in only 1.7 seconds per long CoT on average.
