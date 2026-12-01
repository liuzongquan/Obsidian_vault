---
title: "When Experience Helps or Hinders: Sharing and Policy Reuse in Robot Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38411"
tags: ["机器人学习", "策略复用", "经验共享"]
---

# When Experience Helps or Hinders: Sharing and Policy Reuse in Robot Learning

五组仿真导航实验显示保留控制器学习有益，但加入同伴报告会逆转策略复用的平均收益。

[阅读原文](https://arxiv.org/abs/2611.38411)

## 内容

arXiv:2611.38411v1 Announce Type: cross
Abstract: Robots can improve through practice, reuse strategies that worked before, and learn from other robots. Combining these sources of experience seems a natural way to improve performance, but can they sometimes work against one another? We investigate this question in simulated navigation, where a language model revises movement strategies from task reports while each robot learns through trial and error. Five connected experiments examine how experience contributes to improvement. We compare all eight combinations of sharing reports, reusing strategies, and retaining controller learning, then use alternative systems to examine what requires strategy revision or learned control. We return to saved stages of learning to separate the roles of historical strategies and receiving controllers, before testing performance under environmental change. Across three matched runs, retaining controller learning reduced mean final cost. However, adding peer reports reversed the average benefit of strategy reuse, and a selected fixed strategy remained competitive. Later in training, consulting history worked better than editing it directly. Peer information changed behavior without consistently improving performance, while the value of a revision depended on the receiving controller and its subsequent learning. Environmental change further showed that high final success could conceal failures during adaptation. Together, these findings show that experience can support improvement or interfere with it, depending on how it shapes a strategy, how the receiving robot executes the change, and what happens as learning continues.
