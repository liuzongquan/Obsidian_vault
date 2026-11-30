---
title: "SocialDreamer: Imagining Social Futures for Individual Decision-Making"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37264"
tags: ["SocialDreamer", "社会世界模型", "SOTOPIA"]
---

# SocialDreamer: Imagining Social Futures for Individual Decision-Making

提出自我中心社会世界模型SocialDreamer，显式预测他人反应并据此重加权隐状态假设，SOTOPIA-Hard目标达成分4.49，超直接推理30.5%。

[阅读原文](https://arxiv.org/abs/2611.37264)

## 内容

arXiv:2611.37264v1 Announce Type: new
Abstract: World models use imagined futures to guide action. However, in social environments, the same proposal can elicit different responses because participants have observed different events or interpret them in light of different beliefs and goals. We introduce SocialDreamer, an ego-centric world model that treats other participants' responses as both drivers of social change and evidence about hidden social states. From its interaction history, the ego agent maintains a distribution over structured state hypotheses that distinguish each participant's physical circumstances, available information, and latent mental state. For each proposed action, SocialDreamer explicitly predicts other participants' possible responses, then the possible successor states after each interaction. The ego agent uses these alternatives and their expected values to refine its action. After execution, it reweights the state hypotheses by comparing its predictions with the observed interactions. Our experiment of this framework uses fixed language models. On SOTOPIA-Hard, SocialDreamer achieves a goal-achievement score of 4.49, outperforming direct inference (3.44) by $30.5\%$ and Foresee and Act (3.58) by $25.4\%$.
