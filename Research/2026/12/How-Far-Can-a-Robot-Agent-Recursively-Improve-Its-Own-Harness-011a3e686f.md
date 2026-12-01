---
title: "How Far Can a Robot Agent Recursively Improve Its Own Harness?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39595"
tags: ["机器人Agent", "递归自改进", "Harness"]
---

# How Far Can a Robot Agent Recursively Improve Its Own Harness?

让机器人Agent仅改写自身Harness，在六轴机械臂九工具任务上达到L3并出现一次L4提升，未证明L5安全递归增益。

[阅读原文](https://arxiv.org/abs/2611.39595)

## 内容

arXiv:2611.39595v1 Announce Type: cross
Abstract: Robots increasingly carry out tasks on their own, yet making them better is still largely driven by people. Recursive self-improvement would let a robot improve both how it acts and how it improves, without giving up safety. We ask how far a robot agent can go toward this when the only thing it may change is its own harness, the text its frozen language model reads. We grade the answer on a recent six-level scale of physical recursive self-improvement. Our agent drives a simulated six-axis arm through nine low-level tools. A proposer rewrites the rules and evidence-cited facts in its harness, a static gate and a paired validation decide which rewrites are kept, and every gain is measured on task families the procedure never sees. The answer is: across tasks, yes (L3); improving how it improves, one promoted step whose advantage is not resolved over runs (L4); verified and safe recursive gain, not shown (L5). Kept harnesses pass 18 to 42 more of 99 held-out episodes than the starting harness, and under a fixed request budget what they learn is request economy, not the body. At the meta level the procedure first drifted toward the body; a rewrite was promoted only after we added a gate that keeps the method robot-agnostic. Every held-out table contact came from an improved harness and from one finger part that no tool reports, so such hazards must be protected constraints.
