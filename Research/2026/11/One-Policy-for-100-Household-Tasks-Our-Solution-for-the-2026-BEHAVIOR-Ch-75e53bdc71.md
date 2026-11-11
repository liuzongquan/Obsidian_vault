---
title: "One Policy for 100 Household Tasks: Our Solution for the 2026 BEHAVIOR Challenge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14432"
tags: ["VLA", "BEHAVIOR", "GPT-6 Astra"]
---

# One Policy for 100 Household Tasks: Our Solution for the 2026 BEHAVIOR Challenge

提出单一VLA模型完成BEHAVIOR 100项家务任务，14项改由GPT-6 Astra编码代理控制。

[阅读原文](https://arxiv.org/abs/2611.14432)

## 内容

arXiv:2611.14432v1 Announce Type: cross
Abstract: We describe our solution for the 2026 BEHAVIOR Challenge: 100 long-horizon household tasks in the OmniGibson simulator. We placed 9th on the final leaderboard, the only independent team in the top 10. The core of the solution is a single vision-language-action (VLA) model, one checkpoint for all 100 tasks, built on our 1st-place 2025 solution, which is based on $\pi\_{0.5}$. On the 50 tasks shared with 2025, its Q rises from 0.260 to 0.371; across all 100 tasks it scores 0.392. Our main conclusion from 2025 was that the model was undertrained, so most of the 2026 work went into training the model for longer, optimizing some training parameters, making each training step slightly faster and reducing the gradient noise: a migration from 50 to 100 tasks (semantic stages built from the demonstrations' skill annotations, task and stage embeddings of new tasks warm-started from similar old ones, and a 21-dimensional action space matching the teleoperation controls); variance-reduced multi-sample flow matching with a simple noise-vs-compute model that picks the number of action-expert samples per observation without ablations; and a 200k-step training run, about one pass over the 211M frames of the demonstrations. A cloud evaluation infrastructure keeps a shared record with provenance, episode diagnostics and restorable simulator states, and runs six simulators on one GPU together faster than real time. On top of the learned policy, 14 tasks are routed to a GPT-6 Astra coding agent that controls the robot through observation and motion tools, starting every episode from a frozen copy of its own practice session on training instances. Across these 14 tasks, Astra's mean Q is 0.639, against 0.108 for the learned policy. The public submission included only part of the Astra results and scored 0.446 Q with 27.3% full-task success.
