---
title: "Making Koopman Control Guarantees Hold on Robots"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20402"
tags: ["Koopman控制", "TIK", "机器人稳定"]
---

# Making Koopman Control Guarantees Hold on Robots

给出潜空间稳定性可转移到真实系统的条件并提出TIK，仿真40个控制器均稳定。

[阅读原文](https://arxiv.org/abs/2611.20402)

## 内容

arXiv:2611.20402v2 Announce Type: replace-cross
Abstract: Koopman operator theory lets linear controllers handle nonlinear robots: an encoder lifts the state into a latent space with approximately linear dynamics, on which LQR or MPC is designed. A controller that stabilizes the latent model, however, may fail to stabilize the real nonlinear system. Stability is analyzed on latent rollouts, where the linear model propagates its own predictions, but on the robot the nonlinear dynamics produce each next state, which the controller re-encodes at every step. We prove that latent stability transfers to the robot when the latent model reproduces the true closed-loop dynamics to first order on the embedding's tangent space at the target. We also derive a margin for approximate matching and show that an open-loop stable latent model cannot match the plant's linearization at an unstable equilibrium. We propose Tangent-Invariant Koopman (TIK), which estimates a local plant linearization from offline transitions and builds first-order matching to it into the Koopman matrices. At the target, TIK's feedback gain equals the LQR gain of this linearization, and a bilinear input term models state-dependent actuation during large maneuvers. On four simulated open-loop unstable benchmarks, all 40 Standard Koopman controllers stabilize their latent models but are locally unstable on the real system, whereas all 40 TIK controllers stabilize it. An offline stability test with empirical curvature estimates identifies the stable TIK controllers on two cart-pole systems but is inconclusive under high noise. Given explicit model-error and curvature bounds, an invariant terminal set guarantees constraint satisfaction under local feedback after entry. TIK reaches 88% success in constrained cart-pole swing-up with a 0.25 ms planning budget and controls simulated seven-joint arms within 1~5 ms per step.
