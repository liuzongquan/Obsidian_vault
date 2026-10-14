---
title: "Behavior Uncloning: Distilling Mode Redirection into Policy Weights without Inference-Time Steering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.29201"
tags: ["MoRE", "模式重定向", "策略蒸馏"]
---

# Behavior Uncloning: Distilling Mode Redirection into Policy Weights without Inference-Time Steering

提出MoRE，通过短暂去克隆步骤把模式重定向信号蒸馏进策略权重，部署成功率平均提升44个百分点。

[阅读原文](https://arxiv.org/abs/2606.29201)

## 内容

arXiv:2606.29201v3 Announce Type: replace-cross
Abstract: Behavior-cloned policies often learn multiple behavior modes from demonstration datasets, including modes that are unsafe or otherwise undesired at deployment. For example, a policy trained on diverse handover demonstrations may learn to pass a knife blade-first. Standard remedies such as data curation and inference-time steering either require access to the original demonstrations for full retraining or add substantial inference-time overhead. To address this gap, we propose MoRE(Mode Redirection), which redirects policy rollouts toward desired behavior modes through a short "uncloning" step. Specifically, MoRE distills the redirection signal from a temporary mode classifier into the policy weights to steer behavior. A retain loss balances this edit by preserving desired-mode competence, allowing the standalone policy to suppress unwanted modes with zero inference-time overhead. Across eight simulated and real-world tasks, MoRE improves the average deployment success rate (SR) by 44 percentage points over the original mixed-mode policy. Among all compared adaptation and steering baselines, MoRE achieves the strongest SR and approaches the filtered-data retraining reference, while preserving task competence and inference speed. MoRE also generalizes across robot policy backbones, including Diffusion Policy and the Pi0.5 VLA, diverse task categories, and real-world deployments.
