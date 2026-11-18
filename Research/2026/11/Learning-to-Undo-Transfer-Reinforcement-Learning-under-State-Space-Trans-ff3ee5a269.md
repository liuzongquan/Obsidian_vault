---
title: "Learning to Undo: Transfer Reinforcement Learning under State Space Transformations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23081"
tags: ["迁移RL", "undo映射", "样本效率"]
---

# Learning to Undo: Transfer Reinforcement Learning under State Space Transformations

研究MDP状态空间变换下的迁移RL，学习undo映射并证明样本复杂度优于从头训练。

[阅读原文](https://arxiv.org/abs/2611.23081)

## 内容

arXiv:2611.23081v1 Announce Type: cross
Abstract: Transfer learning in reinforcement learning (RL) has shown strong empirical success. In this work, we take a more principled perspective by studying when and how transferring knowledge between MDPs (a source and a target) can be provably beneficial. Specifically, we consider the case where there exists an undo map such that applying this map to the target's state space recovers the source exactly. We propose an algorithm that learns this map by matching state feature statistics gathered from both MDPs, and then uses it to transfer the source policy to the target. We theoretically justify the algorithm by analyzing the setting when the undo map is linear and the source is linearly-$Q^\star$ realizable, where our approach has strictly better sample complexity than tabula rasa RL in the target MDP. Empirically, we demonstrate that these benefits extend beyond this regime: on challenging continuous control tasks and Atari games, our method achieves significantly better sample efficiency. Overall, our results highlight how shared structure between tasks can be leveraged for efficient transfer of policies across environments.
