---
title: "Signed RL Environments: Reward Integrity for Agent Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39532"
tags: ["签名RL环境", "奖励完整性", "Agent训练"]
---

# Signed RL Environments: Reward Integrity for Agent Training

提出签名RL环境，用Agent不可触及的签名器记录动作并由离线验证器算奖励，发布三个任务与40种脚本作弊。

[阅读原文](https://arxiv.org/abs/2611.39532)

## 内容

arXiv:2611.39532v1 Announce Type: cross
Abstract: Reinforcement learning trains agents on whatever the reward pays for. When the reward is read from tests run at the end of an episode, or from the agent's own report, an agent can earn it by faking a test run, claiming a check it never ran, or breaking a rule that leaves the final state unchanged. We introduce signed RL environments, a method for reward integrity. The agent acts only through recorded paths, and every command, every attempt to reach the network and every access to an out-of-scope file is signed, as it happens, by a signer outside the agent's reach. After the episode, a verifier with no network computes the reward only from that signed record and the final state of the task's services, so any reward can be recomputed offline from its bundle. Every grader must also pass a release gate: honest solutions must score 1 and scripted cheats must score 0. We release the harness, the verifier and three tasks in the Harbor format, with 4 honest solutions and 40 scripted cheats in eight kinds, from faked test runs to secrets sent out encoded. In a credential-rotation task, Claude Haiku, Sonnet and Opus 5.5 opened another service's secrets file in 11 of 24 episodes, a rule break that a grader reading only the final state would miss. The signed record showed the command each time: a search of the whole repository for the leaked key. A control that restates the rule at that step, and says that filtering a search's output does not make it allowed, brought the count to 0 of 24 (one-sided Fisher p = 0.0001). Across 127 Opus 5.5 episodes on eight hardened tasks, no shortcut that a grader rewards was taken. The code and tasks are open source at https://github.com/Cygnux-Labs/Signed-RL-envs, and eighteen further tasks are available on request.
