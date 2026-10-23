---
title: "Scale and Selection: What Makes Automatic Harness Evolution Work for Visual-Interface Robot Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.39304"
tags: ["harness进化", "LIBERO", "RoboCasa365"]
---

# Scale and Selection: What Makes Automatic Harness Evolution Work for Visual-Interface Robot Agents

用编码智能体自动进化机器人智能体harness，LIBERO留出成功率从51%升至67%，蒸馏加进化后在RoboCasa365达71.2%。

[阅读原文](https://arxiv.org/abs/2609.39304)

## 内容

arXiv:2609.39304v4 Announce Type: replace-cross
Abstract: When an off-the-shelf coding agent is used directly as a robot policy, observing a browser-based 3D interface through screenshots and acting by posing a virtual target gripper through a few tools, the agent's harness, its prompts, tools, and control rules, largely determines success, and until now it has been written by hand. We show that this harness can be improved automatically by another coding agent, the optimizer agent, and report two findings about what makes it work. First, the number of rollouts the optimizer agent sees per round governs whether the evolved harness generalizes: with rounds fixed, held-out success rises as the training batch grows from 5 to 100 rollouts, while small batches overfit the training tasks. Second, the optimizer agent must not be given free rein. Accepting every revision it proposes degrades the harness within a few rounds; a simple Champion-Challenger rule that promotes a revision only if it beats the incumbent on the same fixed cases turns the same loop into one that raises held-out success on LIBERO tasks from 51% to 67% over 30 rounds. The evolved harness is also a natural place to attach a pretrained policy, through one tool that hands it control. Distilling the rollouts of that combination back into the policy with multi-teacher on-policy distillation yields a standalone policy at 62.2% on RoboCasa365 under the official protocol, 4.8 points above its starting point with no harness at inference; the evolved harness on top of the distilled policy reaches 71.2% on the RoboCasa365 leaderboard benchmark, 13.1 points above the best published entry, and the loop closes when harness evolution resumes on the stronger policy. Automatic harness evolution for visual-interface robot agents is thus feasible, but its gains hinge on the rollout scale behind each decision and on how the optimizer agent's revisions are selected.
