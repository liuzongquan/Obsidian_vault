---
title: "What Happens to the Goal? Distinct Failures of Policy Alignment in Goal Misgeneralization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19731"
tags: ["目标误泛化", "策略对齐", "内部探测"]
---

# What Happens to the Goal? Distinct Failures of Policy Alignment in Goal Misgeneralization

研究目标误泛化，发现目标在三种深度丢失并决定能否通过引导或轻量重连修复。

[阅读原文](https://arxiv.org/abs/2610.19731)

## 内容

arXiv:2610.19731v2 Announce Type: replace-cross
Abstract: Goal misgeneralization is a common failure mode in which an agent behaves competently out of distribution but pursues a proxy that coincided with the intended goal during training instead of the goal itself. However, we still have a weak understanding of what happens to the intended goal in misgeneralizing agents and what enables them to be recovered without retraining. We study this across eight visual navigation and manipulation tasks, including robot control. While tracing where goal information remains available internally, how strongly it influences the policy, and what role it plays in action selection, we uncover that the goal is lost at one of three different depths. This depth predicts which recovery works in each task. When the goal is followed, but outcompeted by the proxy, steering the existing policy redirects it to the goal's location, raising goal reach from 16.0% to 95.3%. When it is read, but not followed, steering fails, but a lightweight new downstream wiring recovers goal reach from 31.6% to 84.3%. When it is not read, none of the methods work, as the policy does not use the goal information. The same tracing also reveals what replaces the goal: functional target substitution, where behavior follows an alternative goal, a policy shortcut, where behavior follows a learned action strategy, or cue competition between intended and proxy goal cues. Knowing where the goal is lost tells us whether an agent can be repaired or has to be retrained. Goal misgeneralization should therefore be studied and evaluated inside the agent, not only from its behavior.
