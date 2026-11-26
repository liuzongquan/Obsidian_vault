---
title: "Effect of class proportion shifts on classifier curvature"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34702"
tags: ["类别比例", "Hessian迹", "CIFAR-10"]
---

# Effect of class proportion shifts on classifier curvature

研究CIFAR-10类别比例变化对分类器输出层损失曲率的影响并做预测检验。

[阅读原文](https://arxiv.org/abs/2611.34702)

## 内容

arXiv:2611.34702v1 Announce Type: cross
Abstract: Changing the class mix can alter mean loss without changing the classifier. To distinguish this reweighting from changes in the model itself, we studied ten-class CIFAR-10 classification in separate branches for two target classes, measuring the trace of the loss Hessian with respect to the output-layer parameters on fixed images of each target class. Across ten new initialisations, after 60 updates to the output layer with frozen features, the trace changed by -0.152% on average in branches where the target class share rose from 10% to 19%, and by +0.071% in branches where it fell to 1%, relative to each branch's initial trace. These changes do not isolate the effect of class share from that of the assigned training images. We developed a forecast based on initial class gradients after examining the first experiment's results and then tested it prospectively without modification. For direct increases from 10% to 19%, rather than increases after a deficit, its mean absolute error was 0.022 percentage points on the initial-trace scale, compared with 0.152 for a zero-change forecast and 0.104 for equally weighted gradients. Using the assigned class proportions improved the forecast of how much the trace would change.
