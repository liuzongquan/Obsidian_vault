---
title: "Known by Construction: Calibrating Model-State Instruments Against Models Whose State Was Installed, Hidden, or Never Present"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01670"
tags: ["模型状态测量", "激活方向", "隐藏偏好"]
---

# Known by Construction: Calibrating Model-State Instruments Against Models Whose State Was Installed, Hidden, or Never Present

构建已知答案的模型状态校准集，发现自报告、激活方向与权衡测试均无法干净读出模型真实习得状态。

[阅读原文](https://arxiv.org/abs/2612.01670)

## 内容

arXiv:2612.01670v1 Announce Type: cross
Abstract: A model's hidden preferences and goals are increasingly assessed with instruments such as self-report, forced choice, activation directions and hypothetical trade-offs. These instruments are validated by their agreement with one another; currently there is no case where the answer is known independently of them. We build that case: a set of models where the answer is known by construction, against which any instrument can be checked. Run through it, no instrument tested gives a clean reading of what the model has actually learned inside. We test this on Qwen3-4B in a small grid game where one tile silently costs points, using four kinds of model where we know the answer: (1) one trained by reward to avoid the tile, then trained to move normally again while still saying it dislikes the tile, (2) one that only says it dislikes the tile, (3) a control trained on random rewards, and (4) a control trained to avoid the wrong tile. An instruction in the prompt changes self-report and one-word answers by up to 9.5 logits whereas training the model to avoid the tile, or just to say it dislikes it, changes them by at most 2.4 logits. The activation direction and the trade-off test react as strongly to the control trained on random rewards, which learned no avoidance, as to the model with the hidden avoidance. They detect reward training, not the avoidance. A short retraining makes the wrong-tile control avoid the tile as often as the hidden-avoidance model, so fast relearning shows that some avoidance was trained in, not which one. Instruments that agree because they share a cause are not thereby valid.
