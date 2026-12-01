---
title: "ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38435"
tags: ["ReflexMem", "VLA记忆", "机器人操作"]
---

# ReflexMem: Fast, Verified Memory for Agentic Vision-Language-Action Policies

ReflexMem用轻量感知程序与验证器写入可读任务状态，两个真机任务60/60成功，写入每帧仅0.16ms。

[阅读原文](https://arxiv.org/abs/2611.38435)

## 内容

arXiv:2611.38435v1 Announce Type: cross
Abstract: Vision-language-action (VLA) policies act on the current observation, yet many manipulation tasks hinge on facts that are no longer visible: how many times a lamp blinked, which bin holds an object, whether the last placement succeeded. Existing memory-augmented VLAs either compress visual history into tokens that the policy must learn to decode, or let a vision-language model (VLM) write the memory once per decision, which can miss brief events between calls and may record what was commanded rather than what happened. Our key insight is that writing a memory and reading it have different requirements: writing must be fast and verified, while reading needs reasoning only when the memory changes. To this end, we propose ReflexMem, a memory layer for agentic VLA systems, in which a language-level planner steers a VLA policy. Lightweight perception programs process the observation stream on a CPU and detect candidate events; a verifier confirms events caused by the robot before they are written to an explicit, human-readable task state; and a subgoal writer is invoked when this state changes rather than at every decision, passing a short instruction for the next step to a VLA policy whose architecture is unchanged. With $\pi\_{0.5}$ as the policy, ReflexMem completes 60 of 60 trials on two real-robot tasks, twice the strongest baseline on bean scooping, and achieves 92.9% on RoboMME with agent-written motion routines, within about three points of ground-truth memory, and 88.0% on the single-fact tasks of RMBench. The write path costs as little as 0.16 ms per camera frame, orders of magnitude below a VLM call.
