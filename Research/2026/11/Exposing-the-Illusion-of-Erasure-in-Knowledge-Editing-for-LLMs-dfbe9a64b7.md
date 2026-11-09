---
title: "Exposing the Illusion of Erasure in Knowledge Editing for LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.23276"
tags: ["知识编辑", "对抗诱导", "低秩更新"]
---

# Exposing the Illusion of Erasure in Knowledge Editing for LLMs

从对抗诱导角度揭示知识编辑未真正擦除事实，低秩更新重分布并抑制原知识，易被间接提示绕过。

[阅读原文](https://arxiv.org/abs/2606.23276)

## 内容

arXiv:2606.23276v3 Announce Type: replace-cross
Abstract: Knowledge Editing (KE) has emerged as a frontier for updating specific facts in LLMs without costly retraining, but its reliability and underlying mechanisms remain poorly understood. In this work, we examine KE from an adversarial elicitation perspective, revealing that edited knowledge is often not fully erased and continues to surface, with consistent failures observed across diverse model architectures. To explain this behavior, we conduct a mechanistic analysis of popular KE methods. We show that low-rank updates do not overwrite existing knowledge but instead redistribute it within the model's representation space. Furthermore, we find that these methods act as targeted suppression mechanisms that reduce the likelihood of expressing original facts, rather than removing them from the model. Analysis of the loss landscape reveals that edited knowledge lies in narrow, anisotropic regions that are highly sensitive to perturbations, making them highly vulnerable to indirect prompting and adversarial attacks. By exposing these profound architectural vulnerabilities, our work proves that KE algorithms are inherently bypassable and motivates a fundamental reevaluation of how we deploy post-hoc updates in several LLM applications.
