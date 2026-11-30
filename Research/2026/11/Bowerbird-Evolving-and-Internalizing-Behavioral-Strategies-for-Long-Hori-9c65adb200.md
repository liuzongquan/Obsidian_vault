---
title: "Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37943"
tags: ["Bowerbird", "多模态Agent", "视觉编码"]
---

# Bowerbird: Evolving and Internalizing Behavioral Strategies for Long-Horizon Visual Coding

提出步级评估加策略演化与内化的框架，长程视觉编码任务整体分数提升18.8%，token与轮次分别减少31.8%和32.2%。

[阅读原文](https://arxiv.org/abs/2611.37943)

## 内容

arXiv:2611.37943v1 Announce Type: new
Abstract: Multimodal agents can now develop websites from reference screenshots through long-horizon workflows of perception, coding, and verification. Existing methods typically train agents through supervised fine-tuning (SFT) on trajectories selected by final task outcomes, or reinforcement learning (RL) with trajectory-level rewards. However, even successful trajectories can contain redundant actions, regressions, or inadequate verification. Outcome-level supervision provides limited feedback on which intermediate steps to reinforce and which to correct. In this paper, we propose Bowerbird, a framework that combines step-level evaluation, feedback-guided strategy evolution, and strategy internalization. Specifically, step-level evaluation provides dense progress feedback by rewarding newly passed functional and visual checks, penalizing regressions, and accounting for turn and token costs. Using this feedback, strategy evolution develops a self-evolving behavioral playbook without updating model parameters, retaining only revisions that improve validation performance. Strategy internalization supplies the evolved playbook as privileged input during SFT, followed by RL with dense step rewards and no playbook. At inference, the agent requires no additional strategy guidance. Across challenging visual coding tasks, Bowerbird improves the overall score over outcome-based training by 18.8%, while reducing token usage and interaction turns by 31.8% and 32.2%, respectively. It also achieves state-of-the-art results among models below 500B parameters and even matches closed-source models.
