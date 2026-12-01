---
title: "VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39287"
tags: ["VeloLoop", "流匹配", "机器人操作"]
---

# VeloLoop: Mixture-of-Loops Observation Encoders for Flow-Matching Manipulation Policies

提出VeloLoop，用权重共享的循环Transformer编码多模态观测，在桌面机械臂上臂误差3.24度，循环起正则化作用。

[阅读原文](https://arxiv.org/abs/2611.39287)

## 内容

arXiv:2611.39287v1 Announce Type: cross
Abstract: We present VeloLoop, a multimodal flow-matching policy for robotic manipulation whose observation encoder is a looped Transformer built on the Mixture-of-Loops Transformer (MoLT). One weight-shared stack is applied several times to the camera, language and proprioceptive tokens. Every loop restarts from the input embeddings and receives feedback only as key-value memory from the previous loop, read under a single softmax with the loop's own per-layer key-value pairs. A cross-only decoder serves as a flow-matching action expert and never feeds back into the loop. We adapt MoLT's strict-prefix memory rule to bidirectional observation contexts and train with loop forcing, an action loss after every loop. On 1,116 teleoperated pick-and-place demonstrations on a 6-DoF tabletop manipulator, under one shared protocol, VeloLoop reaches an arm error of $3.24^\circ$ over 1.6s action chunks on 56 held-out episodes (holding the current pose: $4.90^\circ$), on par with ACT ($3.22^\circ$) and Diffusion Policy ($3.21^\circ$) and behind the robot-pretrained, 450M-parameter SmolVLA ($3.03^\circ$). Looping acts as a training-time regulariser: a parameter-matched non-looped ablation overfits, from $3.26^\circ$ to $3.59^\circ$ while VeloLoop stays within $0.05^\circ$ of its best, and it is lower at every equal step count from 20k steps on. Extra loops do not help at inference; thanks to loop forcing, one loop matches three, so the benefit comes at the inference cost of a plain encoder. Closed-loop on the real arm, VeloLoop ran an uninterrupted 11-minute session, holding the block in 17 of 25 grasp attempts and placing it at the box 14 times, at 35 ms per 48-step chunk.
