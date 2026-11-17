---
title: "Interpreting and Controlling Model Behavior via Constitutions for Atomic Concept Edits"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.00092"
tags: ["原子概念编辑", "模型行为", "GPT-5"]
---

# Interpreting and Controlling Model Behavior via Constitutions for Atomic Concept Edits

用原子概念编辑学习自然语言宪法，行为控制成功率平均提升1.86倍并揭示各模型偏好差异。

[阅读原文](https://arxiv.org/abs/2602.00092)

## 内容

arXiv:2602.00092v2 Announce Type: replace-cross
Abstract: We introduce a black-box interpretability framework that learns a verifiable constitution: a natural language summary of how changes to a prompt affect a model's specific behavior, such as its alignment, correctness, or adherence to constraints. Our method leverages atomic concept edits (ACEs), which are targeted operations that add, remove, or replace an interpretable concept in the input prompt. By systematically applying ACEs and observing the resulting effects on model behavior across various tasks, our framework learns a causal mapping from edits to predictable outcomes. This learned constitution provides deep, generalizable insights into the model. Empirically, we validate our approach across diverse tasks, including mathematical reasoning and text-to-image alignment, for controlling and understanding model behavior. We found that for text-to-image generation, GPT-Image tends to focus on grammatical adherence, while Imagen 4 prioritizes atmospheric coherence. In mathematical reasoning, distractor variables confuse GPT-5 but leave Gemini 2.5 models and o4-mini largely unaffected. Moreover, our results show that the learned constitutions are highly effective for controlling model behavior, achieving an average of 1.86 times boost in success rate over methods that do not use constitutions. Our open-sourced code can be found at https://github.com/google-deepmind/atomic\_concept\_edits
