---
title: "Why Latent Actions Fail, and How to Prevent It"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.20223"
tags: ["潜在动作模型", "外生状态", "理论分析"]
---

# Why Latent Actions Fail, and How to Prevent It

扩展线性潜在动作模型显式建模外生状态，理论说明重建目标会编码无关信息，并验证辅助动作监督的作用。

[阅读原文](https://arxiv.org/abs/2605.20223)

## 内容

arXiv:2605.20223v4 Announce Type: replace
Abstract: Latent action models (LAMs) aim to learn action-like representations from unlabeled videos by compressing frame-to-frame changes. The frames of in-the-wild videos, however, contain not only the agent's own state but exogenous state such as background clutter. Since the exogenous state introduces changes unrelated to actions, it hinders reliable latent action learning. This paper investigates this problem analytically by extending a linear LAM framework to explicitly model exogenous state. Our analysis reveals two insights: (1) minimizing the standard reconstruction objective produces latent actions that encode exogenous information from future observation; and (2) learning in a representation space that focuses on endogenous components is a key to mitigating the interference of noise. We further show that previously proposed auxiliary objectives, such as action-supervision, provably encourage latent actions to be consistent across exogenous states. These findings are validated through experiments on both linear and nonlinear LAMs, providing a unified theoretical analysis of how exogenous state hinders latent action learning and why common remedies work.
