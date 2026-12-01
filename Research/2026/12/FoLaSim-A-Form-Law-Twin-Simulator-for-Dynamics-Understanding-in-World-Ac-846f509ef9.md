---
title: "FoLaSim: A Form-Law Twin Simulator for Dynamics Understanding in World Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39527"
tags: ["FoLaSim", "世界动作模型", "物理规律"]
---

# FoLaSim: A Form-Law Twin Simulator for Dynamics Understanding in World Action Models

提出FoLaSim形式律孪生模拟器，用正向合成与逆向读出检验世界动作模型是否遵循物理律，发现四个原生视频模型难适应律变化。

[阅读原文](https://arxiv.org/abs/2611.39527)

## 内容

arXiv:2611.39527v1 Announce Type: cross
Abstract: World action models increasingly act and plan through forecasts, yet a plausible video can hide whether a forecast responds correctly to physical interventions. We present FoLaSim, the first form-law twin simulator, making physical law controllable across visible forms and measurable from predicted motion. Its forward half synthesizes and certifies systems that share a law across forms or change the law within one form, including rigid robots in contact. Its inverse half reads state and video forecasts into unexplained effort in SI units and an implied law. Four complementary tests on these twins jointly characterize correctness within a declared law class. Across nineteen robots, certified law twins agree to machine precision in contact. With exact states, unexplained effort detects faults with larger margins than trajectory error, identifies laws through unknown contact forces, and anticipates decision regret. Canonical-coordinate models benefit from law-matched evidence, whereas four native video models fail to adjust to changed laws in controlled out-of-distribution tests. Training studies show how law variation and excitation shape the use of motion and effort. On an arm corpus that varies the law within one form, a compact response model reads the law from evidence, with mean error below $0.06^\circ$ and millisecond batch inference; trained on one law, it ignores this evidence. With frozen weights, it predicts real arm motion and selects commands that reduce measured cost by 23% across three reaching tasks. On the real arm, a payload's law appears in the servo effort, not the motion.
