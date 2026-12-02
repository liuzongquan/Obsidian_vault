---
title: "Plan2Pose: Prescient Downward Refinement of Symbolic Plans over Long Horizons"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00532"
tags: ["Plan2Pose", "符号规划", "位姿细化"]
---

# Plan2Pose: Prescient Downward Refinement of Symbolic Plans over Long Horizons

提出Plan2Pose，用Transformer嵌入符号计划并学习满足关系的位姿场。

[阅读原文](https://arxiv.org/abs/2612.00532)

## 内容

arXiv:2612.00532v1 Announce Type: cross
Abstract: Task and motion planning uses symbolic abstractions to determine a high-level, symbolic action plan, and then refines the actions into continuous robot configurations. This downward refinement typically makes use of hand-designed samplers, constraint solvers, or predicate-specific learned models, which require hand-crafted predicate-specific supervision or losses. Learned models are myopic and only consider the current configuration's requirements, producing refinements that may cause subsequent actions to be unrealizable. This is particularly problematic in long-horizon tasks that require many sequential refinements. We propose a refinement learning method that is prescient where needed, i.e., it learns the relevant aspects of the remaining plan instead of myopically focusing on the current action. In contrast to previous approaches, we use a predicate-agnostic approach that avoids hand-crafted predicate-specific losses.
Given a PDDL plan and an object-segmented point cloud of the initial scene, a transformer embeds the whole action sequence. For a given state, we learn placement fields that are composed to produce an SE(3) pose that satisfies all object relations described in the state. These placement fields are learned without predicate-specific losses, evaluators, or hand-coded geometric semantics, but rather purely from learning to replicate the distributions seen in demonstrations. Our approach, Plan2Pose, is trained on synthetic rearrangement plans of at most nine states and outperforms existing baselines on target-atom satisfaction, especially on OOD plan lengths. Under autoregressive rollout on 200 plans of length 17-20, Plan2Pose satisfies 95.5% of state atoms in the final state, compared to 58.4-76.8% achieved by learned baselines. Plan2Pose transfers zero-shot to real point clouds, and fine-tuning adds new predicates without forgetting.
