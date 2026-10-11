---
title: "SAFETY SENTRY: Context-Aware Human Intervention via EXECUTE-ASK-REFUSE Routing"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.13594"
tags: ["SafetySentry", "执行询问拒绝", "护栏"]
---

# SAFETY SENTRY: Context-Aware Human Intervention via EXECUTE-ASK-REFUSE Routing

提出Safety Sentry，将智能体动作路由为执行、询问或拒绝，单次解码实现风险自适应护栏。

[阅读原文](https://arxiv.org/abs/2607.13594)

## 内容

arXiv:2607.13594v2 Announce Type: replace
Abstract: LLM agents act on real-world environments through tool calls, and a single misjudged action can cause irreversible harm. The standard safeguard is a guard model that labels each proposed action as safe or unsafe, but this binary view conflates two distinct decisions: whether the action is harmful in itself, and whether it is appropriate given the user's context. It also operates at the granularity of action categories rather than individual instances, producing routine interruptions that erode autonomy and train users to wave through the most consequential alerts. We reframe the problem as a per-instance three-way routing decision over {EXECUTE, ASK, REFUSE} and instantiate it with Safety Sentry, a lightweight guard model whose inference reduces to a single decoding call. A single decoding-time threshold lets one fixed checkpoint be re-positioned across deployments of differing risk tolerance without retraining. Safety Sentry outperforms a broad set of open-weight and frontier closed-source baselines on overall accuracy and safety-related recall, while controlling both directional error rates simultaneously.Code and data are available at https://github.com/safesentry/SAFETY-SENTRY
