---
title: "GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39597"
tags: ["GUIDER 2.0", "意图切换", "移动操作"]
---

# GUIDER 2.0: Switch-Aware Human Intent Inference for Mobile Manipulation

提出GUIDER 2.0，用神经检测器识别人工意图切换并融入概率信念，导航与操作意图切换检测率分别达96.9%和99.11%。

[阅读原文](https://arxiv.org/abs/2611.39597)

## 内容

arXiv:2611.39597v1 Announce Type: cross
Abstract: Shared autonomy for mobile manipulation requires the robot to infer the operator goal during motion. A common challenge arises when the operator switches from one map region, target object, or grasp approach to another mid-trajectory. This paper advances Global User Intent Dual-phase Estimation for Robots (GUIDER) by making it switch-aware. GUIDER 2.0 uses a neural detector to estimate when the operator intent changes and incorporates that evidence into its probabilistic belief update
The same network architecture detects changes in navigation intent (which region the operator is moving toward) and manipulation intent (which object the operator is reaching for). A temporal convolutional network (TCN) and a gated recurrent unit (GRU) encode the previous three seconds of motion. An event-level multilayer perceptron (MLP) combines recent scores and motion summaries to detect intent switches. We generated the training data in simulation. At each decision, a large language model (LLM) selected from navigation targets or grasp options supplied by the simulator and provided a justification based on the episode context. The resulting datasets contain 100000 mobile-base trajectories and 75000 manipulator trajectories.
On test data the detector identifies 96.9% of navigation intent switches and 99.11% of manipulation intent switches within 0.5s of onset. On the original GUIDER dataset, GUIDER 2.0 correctly predicts the final target region in 100/100 trials. Its object and grasping modes each rank the correct target first at contact in 100/100 trials, compared with 99/100 for each original mode. Both pooled paired comparisons show significantly earlier sustained correct predictions. In 65% of 20 recorded real-robot manipulation episodes, the grasping mode of GUIDER 2.0 reaches a sustained correct prediction earlier than the original GUIDER, with a mean improvement of 1.73s across all episodes
