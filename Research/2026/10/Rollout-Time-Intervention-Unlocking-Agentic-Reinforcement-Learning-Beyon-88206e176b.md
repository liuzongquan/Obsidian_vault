---
title: "Rollout-Time Intervention: Unlocking Agentic Reinforcement Learning Beyond Policy Limits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13438"
tags: ["RTI", "智能体RL", "rollout干预"]
---

# Rollout-Time Intervention: Unlocking Agentic Reinforcement Learning Beyond Policy Limits

提出Rollout-Time干预RTI，在rollout阶段利用奖励侧评估标准把失败轨迹转为成功轨迹，过滤分布偏移过大的轨迹后用于策略优化，使策略超越原有能力边界。

[阅读原文](https://arxiv.org/abs/2610.13438)

## 内容

arXiv:2610.13438v1 Announce Type: new
Abstract: Reinforcement learning (RL) has emerged as a key paradigm for improving large language model (LLM) agents, enabling stronger reasoning, planning, and tool-use in interactive environments. However, existing agent RL methods remain fundamentally constrained by an on-policy reasoning bottleneck: when tasks exceed the model's current capability boundary, effective trajectories become extremely sparse and training often collapses. We introduce Rollout-Time Intervention (RTI), a technique designed to elicit successful trajectories beyond the policy's intrinsic exploration capacity. RTI operates by leveraging reward-side evidence (i.e., evaluation rubrics) during rollout to convert erroneous trajectories into successful ones, providing effective learning signals for tasks that the policy rarely solves on its own. Although intervention trajectories are inherently off-policy, we find that they can effectively guide policy optimization when trajectories with excessive distributional shifts are filtered out. Extensive experiments across five benchmarks demonstrate that RTI consistently outperforms RL baselines, enabling the post-trained policy to approach the performance of substantially stronger contemporary LLMs and, more importantly, transcend its original capability boundary. The code is available at https://github.com/Alibaba-NLP/qqr.
