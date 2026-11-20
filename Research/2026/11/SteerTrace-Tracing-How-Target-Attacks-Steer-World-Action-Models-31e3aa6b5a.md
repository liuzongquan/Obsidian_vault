---
title: "SteerTrace: Tracing How Target Attacks Steer World Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25719"
tags: ["SteerTrace", "世界动作模型", "对抗攻击"]
---

# SteerTrace: Tracing How Target Attacks Steer World Action Models

提出SteerTrace对世界动作模型的定向通用攻击，并追踪未来Token与FFN神经元的作用。

[阅读原文](https://arxiv.org/abs/2611.25719)

## 内容

arXiv:2611.25719v1 Announce Type: cross
Abstract: World action models (WAMs) predict future videos and actions with one backbone, and their imagined future is often seen as a safety signal. We introduce SteerTrace, a targeted universal attack on WAMs that also traces its effect inside the model. One $\ell\_\infty$-bounded (4/255) perturbation per model, shared across frames, tasks, and camera views, pushes the executed action toward an attacker-chosen target. On eight WAMs from four families (FastWAM, Faster-WAM, OpenWAM and LingBot-VA) on LIBERO and RoboTwin, it drives task success close to zero and moves the attacked action toward the target. Same-budget noise and BadWAM produce little action shift in the target direction. We use the signed targeted effect to measure how much of the effect each intervention removes or reproduces. Under the standard attack, restoring future tokens removes 61-94% of the targeted effect in the five models whose action experts attend to them. When the attack is constrained to keep the predicted future close to the clean prediction, the targeted effect can become more dependent on current-frame tokens. In three of these five models, restoring current-frame tokens removes 87-99% of the effect, compared with 9-15% for future tokens. In six models, restoring just 0.36% of the FFN neurons in layers 10-29 of the video expert removes 72-96% of the targeted effect. Residual directions 2-16 hold only 11-18% of the shift energy, yet removing them cancels most of the targeted effect.
