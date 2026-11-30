---
title: "Predicting Body-Part Engagement for Humanoid Loco-Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37025"
tags: ["IMPEL", "人形机器人", "动作生成"]
---

# Predicting Body-Part Engagement for Humanoid Loco-Manipulation

IMPEL在生成全身动作前显式预测各身体部位参与度与手部接触状态，仿真成功率74.3%，真机69.4%。

[阅读原文](https://arxiv.org/abs/2611.37025)

## 内容

arXiv:2611.37025v1 Announce Type: cross
Abstract: Humanoid loco-manipulation requires the torso, arms, wrists, hands and base to coordinate their motions throughout a task, with each part serving a distinct role and following its own timing. The prevailing approaches use vision-language-action models (VLAs) or world action models (WAMs) to generate high-dimensional whole-body actions directly from their intermediate representations. However, this paradigm leaves the action head to implicitly infer when and how strongly each body part should engage, which can limit how well VLAs and WAMs learn loco-manipulation. We propose IMPEL to explicitly predict body-part engagement over the action horizon before generating whole-body actions. Body-part engagement describes each part's target-directed participation and the hands' contact state. For training, we recover it from teleoperation demonstrations without annotation or external models by anchoring part targets to later events. An engagement forecaster predicts it from vision-language features and proprioception, and its latent representation conditions the action head as a prior. We validate IMPEL across eight simulated loco-manipulation tasks against GR00T N1.7, $\Psi\_0$, $\pi\_{0.5}$ and DreamZero, and eight real-world Unitree G1 tasks spanning loco-manipulation and standing manipulation. IMPEL reaches 74.3% average success in simulation, 5.0 points above the strongest baseline $\Psi\_0$, and 69.4% on the real robot, 14.4 points above the best of the evaluated baselines. Our project page is available at https://impel-humanoid.github.io/.
