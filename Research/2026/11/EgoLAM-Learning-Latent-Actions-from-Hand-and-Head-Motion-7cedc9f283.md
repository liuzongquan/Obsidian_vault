---
title: "EgoLAM: Learning Latent Actions from Hand and Head Motion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27290"
tags: ["EgoLAM", "潜在动作", "第一视角视频"]
---

# EgoLAM: Learning Latent Actions from Hand and Head Motion

用腕部运动监督潜在动作码并分离相机运动，八个模型中手部运动解码最优，LIBERO平均成功率79.38%。

[阅读原文](https://arxiv.org/abs/2611.27290)

## 内容

arXiv:2611.27290v1 Announce Type: cross
Abstract: Latent action models let a robot policy learn from video by turning the change between two frames into a training target. In egocentric video, a cup can move across the image because a hand pushes it or because the wearer turns. Both changes help predict the next frame, but only the first describes manipulation. During training, EgoLAM supervises the action code with measured wrist motion and supplies camera motion separately to the forward model. Even when the wearer turns while pushing a cup, the training target still describes how the hand pushed it. The action encoder pools object slots around each hand, and wrist translation and rotation can be decoded from the code in a common reference frame. Extracting a code then requires only two RGB frames. Alongside LARYBench classification and regression, we measure how much wrist motion a frozen code retains and how strongly it responds to a synthetic view or lighting change. EgoLAM has the highest hand-motion decoding score among eight evaluated models. Across three LIBERO suites, policies pretrained on its codes and fine-tuned on expert demonstrations achieve 79.38% mean success, 28.73 points above expert behavior cloning and 9.76 points above the strongest other latent action model in each suite on average.
