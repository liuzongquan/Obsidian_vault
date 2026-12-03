---
title: "Grounded Recursive Self-Improvement of Robot Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39595"
tags: ["递归自我改进", "机器人Agent", "harness"]
---

# Grounded Recursive Self-Improvement of Robot Agents

让机器人仅改写自身harness实现递归自我改进，在未见任务族上通过99个留出情节的18-42个，达L3至L4。

[阅读原文](https://arxiv.org/abs/2611.39595)

## 内容

arXiv:2611.39595v2 Announce Type: replace-cross
Abstract: Robots increasingly carry out tasks on their own, yet making them better is still largely driven by people. Recursive self-improvement would let a robot improve both how it acts and how it improves, without giving up safety. We ask how far a robot agent can go toward this when the only thing it may change is its own harness, the text its frozen language model reads. We grade the answer on a recent six-level scale of physical recursive self-improvement. Our agent drives a simulated six-axis arm through nine low-level tools. A proposer rewrites the rules and facts in its harness, each fact grounded in a measurement the robot made; a static gate and a paired validation decide which rewrites are kept, and every gain is measured on task families the procedure never sees. The answer: improvement that carries over to unseen task families, yes (L3); improving the improvement procedure, one promoted step whose advantage is not resolved over runs (L4); verified and safe recursive gain, not shown (L5). Kept harnesses pass 18 to 42 more of 99 held-out episodes than the starting harness, and under a fixed request budget what they learn is mainly request economy, not body knowledge. At the meta level the procedure first drifted toward the body; a rewrite was promoted only after we added a gate that keeps the method robot-agnostic. Every held-out table contact came from an improved harness and from one finger part that no tool reports, so such hazards must be protected constraints. Code is available at https://github.com/Fibonaccirabbit/GroundedRSI.
