---
title: "ViewDreamer: A Robot World Model beyond Fixed Camera Setups"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26981"
tags: ["ViewDreamer", "机器人世界模型", "可变相机"]
---

# ViewDreamer: A Robot World Model beyond Fixed Camera Setups

提出支持可变相机集合的机器人世界模型，通过共享槽令牌提升跨视角一致性并迁移到动作模型。

[阅读原文](https://arxiv.org/abs/2611.26981)

## 内容

arXiv:2611.26981v1 Announce Type: new
Abstract: Video generation models are increasingly important for robot learning, yet most generate each camera view separately or tile all views in a fixed layout. Robot demonstrations, however, are captured by synchronized cameras whose number, placement, and order vary across embodiments. We present ViewDreamer, a single world model that handles variable sets of cameras by disentangling per-view generation from cross-view interaction. Each view follows the generation path of a pretrained single-view model, and views interact only through shared slot tokens. We stabilize multi-view training with a curriculum that gradually increases the number of views. Cross-View Slot Agreement uses visual foundation models to group geometrically and semantically similar regions across views into shared slots. On RoboView-Bench, which covers one to four cameras, ViewDreamer achieves the best generation quality among the models evaluated and improves cross-view consistency over independent per-view generation. These gains carry over to our world-action model (WAM) and action-conditioned world model (AC-WM). Our WAM outperforms the FastWAM-Joint baseline on LIBERO-Plus, RoboTwin 2.0, and RoboDojo, and on a real Franka robot. Both variants improve out-of-domain generalization to various camera settings and scenes.
