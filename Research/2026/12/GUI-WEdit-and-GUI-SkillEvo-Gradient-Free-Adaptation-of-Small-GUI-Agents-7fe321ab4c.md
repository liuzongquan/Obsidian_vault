---
title: "GUI-WEdit and GUI-SkillEvo: Gradient-Free Adaptation of Small GUI Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32332"
tags: ["GUI-WEdit", "GUI智能体", "免梯度适配"]
---

# GUI-WEdit and GUI-SkillEvo: Gradient-Free Adaptation of Small GUI Agents

以免梯度方式适配小型GUI智能体，OSWorld子集得分48.02%与45.47%。

[阅读原文](https://arxiv.org/abs/2611.32332)

## 内容

arXiv:2611.32332v2 Announce Type: replace
Abstract: Small graphical user interface (GUI) agents can execute desktop workflows, but repeated local errors and fragile procedural decisions limit their reliability. We present GUI-WEdit-4B and GUI-SkillEvo-2B, two gradient-free adaptations of GUI-Owl-1.5 backbones. For the 4B model, we use trajectory feedback to construct guarded, closed-form updates to a late multilayer perceptron (MLP), retaining successful states as protection constraints. The final checkpoint changes 23,739,095 parameter values, or 0.535\% of the 4,437,815,808-parameter backbone, within one weight tensor. For the 2B model, an assistant iteratively proposes and refines procedural skills while the model weights remain fixed. On the 361-task OSWorld subset excluding Google Drive tasks, the frozen systems obtain final aggregate scores of 48.02\% and 45.47\%, respectively.
