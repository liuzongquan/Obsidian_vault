---
title: "最佳学习率调度的变分估计"
source: "苏剑林 科学空间"
category: "Research"
score: 82
published: "2026-11-17T15:25:00+08:00"
link: "https://spaces.ac.cn/archives/12010"
tags: ["学习率调度", "变分估计", "Weight Norm"]
---

# 最佳学习率调度的变分估计

苏剑林解读论文提出的方法：将训练动态简化为一维微分方程，用变分思想估计最优学习率调度。

[阅读原文](https://spaces.ac.cn/archives/12010)

## 内容

近日，笔者刷到一篇论文[《Your LR Schedule May Not Be Principled: Effective Learning Rate Scheduling in Weight-Normalized Training》](https://arxiv.org/abs/2610.40362)，里边分享了一种估计最优学习率的新思路：先将模型的训练动态简化成一个一维微分方程，然后在这个微分方程约束之下，基于变分思想去最大化某个目标，从而得到最佳调度。

这个过程最吸引人的地方，不是得到了一个具体公式，而是提供了一种把“训练直觉”翻译成“调度形状”的方法。这篇文章分享笔者阅读过后的理解，并由此做一些延伸。

## 更新规则

原论文考虑的是Weight Norm（下面简称“WN”）类优化器，所以我们也从WN出发，其更新规则为  
\begin{equation}\boldsymbol{\theta}\_{t+1} = \gamma\times\frac{\boldsymbol{\theta}\_t + \eta\_t \boldsymbol{u}\_t}{\Vert\boldsymbol{\theta}\_t + \eta\_t \boldsymbol{u}\_t\Vert}\end{equation}

[[...]](https://spaces.ac.cn/archives/12010 "最佳学习率调度的变分估计")
