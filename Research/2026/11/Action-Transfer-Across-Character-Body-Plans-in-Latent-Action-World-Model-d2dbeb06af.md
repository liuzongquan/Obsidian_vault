---
title: "Action Transfer Across Character Body Plans in Latent-Action World Models: An Empirical Study of Animated Characters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10523"
tags: ["动作迁移", "潜在动作", "角色动画"]
---

# Action Transfer Across Character Body Plans in Latent-Action World Models: An Empirical Study of Animated Characters

构建2D卡通角色基准研究潜在动作跨体型迁移，发现正确动作仅缩小部分预测误差。

[阅读原文](https://arxiv.org/abs/2611.10523)

## 内容

arXiv:2611.10523v1 Announce Type: new
Abstract: Latent-action world models learn actions from video without labels, and recent methods aim to share these actions across bodies. Transfer between 2D characters with different body structures remains underexplored. In this paper, we study whether an action learned from one character can make a character with a different body perform the same action. A cat, a blob and a human can all jump, but each moves its body in its own way. The usual transfer gain mixes body motion with screen movement and can assign a perfect score to a model that ignores its action. To address this, we introduce a transfer score that compares the correct action with wrong ones from the same source. We test five training objectives on a new synthetic benchmark of 2D cartoon characters with six body plans, the standard Sprites benchmark, and 431 selected animal and human animations from DeformingThings4D. With a fixed camera, a baseline that only copies the source's screen movement scores 0.71, as high as most learned models. In contrast, with a camera that follows the body, the best model reaches only 0.46 for an unseen animal family and 0.20 for humans. With this camera, a linear probe identifies the action class of unseen animal families with 66% to 86% balanced accuracy (chance 17%). The learned actions therefore retain information about which action is performed, but the correct action closes only part of the prediction error gap for a new character.
