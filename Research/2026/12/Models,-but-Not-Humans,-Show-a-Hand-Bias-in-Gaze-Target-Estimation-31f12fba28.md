---
title: "Models, but Not Humans, Show a Hand Bias in Gaze Target Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04780"
tags: ["凝视目标估计", "手部偏差", "GazeFollow"]
---

# Models, but Not Humans, Show a Hand Bias in Gaze Target Estimation

发现十种凝视目标估计模型存在预测手部而非真实目标的偏差，人类仅0.7%而模型最高63%。

[阅读原文](https://arxiv.org/abs/2612.04780)

## 内容

arXiv:2612.04780v1 Announce Type: new
Abstract: Gaze target estimation predicts where a person in an image is looking. Existing models are trained and evaluated on natural images wherein people's hands often touch or hold their gaze targets. We reveal that many of these models predict the person's hand rather than the true gaze target, whether or not the hand holds an object, a bias human observers do not share. Using a controlled set of 52 photographs of real scenes that separate the hand from the gaze target by construction, we compare ten models across dedicated gaze target estimation architectures and general-purpose vision-language models, against 225 human observers. Humans chose the hand in only 0.7% of the photographs they judged (5,850 judgments), whereas models chose it in up to 63% of photographs. Digitally removing the hand reduced hand predictions by 13 to 31 percentage points in six of the ten models, and every gaze target estimation model placed less of its heatmap on the hand, even when the hand held nothing. The hand itself thus attracts these predictions. Using over 5,600 controlled image manipulations, we show that a hand moved into the scene pulls every gaze target estimation model's prediction, increasingly as it enters the person's line of sight, and that seven of eight models prefer hands over equally salient objects. Removing the training images whose gaze target is in or near the hand reduces the hand bias of Gaze-LLE from 63% to 38% at little cost to benchmark accuracy, and that of a second architecture, ViTGaze, from 40% to 19%, whereas removing as many random images does not. Accuracy on the GazeFollow benchmark is not significantly correlated with this bias on our controlled dataset. Our dataset and counterfactual manipulations provide a direct test of this bias that standard benchmarks miss. Code, human data and a hand-bias test for gaze models: https://github.com/srijitakarmakar/hand-bias-gaze
