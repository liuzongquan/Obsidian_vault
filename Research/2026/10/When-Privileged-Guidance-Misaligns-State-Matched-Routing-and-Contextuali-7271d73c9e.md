---
title: "When Privileged Guidance Misaligns: State-Matched Routing and Contextualized Self-Distillation for Multi-Turn Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.05219"
tags: ["SMRC-SD", "多轮智能体", "自蒸馏"]
---

# When Privileged Guidance Misaligns: State-Matched Routing and Contextualized Self-Distillation for Multi-Turn Agents

提出状态匹配路由与情境化自蒸馏SMRC-SD，仅在状态兼容轮次蒸馏，在ALFWorld、WebShop与工具使用任务上优于全路径蒸馏。

[阅读原文](https://arxiv.org/abs/2608.05219)

## 内容

arXiv:2608.05219v2 Announce Type: replace
Abstract: Multi-turn agents trained with sparse outcome rewards receive limited supervision for intermediate decisions. Privileged on-policy self-distillation provides denser guidance by having a synchronized teacher re-score student responses with training-only references. However, the student may take different actions or complete subgoals in another order, reaching states for which the reference provides no applicable continuation. The resulting state--reference mismatch can lead the reference-conditioned teacher to penalize valid actions. We introduce State-Matched Routing and Contextualized Self-Distillation (SMRC-SD), which uses the student's reached state to decide when and how a reference should guide the student. At each turn, SMRC-SD checks state compatibility with the reference, distills only on matched turns, and contextualizes the reference by augmenting it with a reached-state summary and a compatible continuation. At inference, the policy requires neither references nor state matching. Experiments spanning three model sizes show gains over unconditional full-path self-distillation in embodied interaction (ALFWorld), web navigation (WebShop), and tool use (FTRL). FTRL-trained policies also transfer to BFCL and ToolHop without additional training. Code is available at https://github.com/liujunzhuo/SMRC-SD.
