---
title: "B-OPSD: On-Policy Self-Distillation with Self-Generated Problem Briefs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19273"
tags: ["B-OPSD", "自蒸馏", "AIME"]
---

# B-OPSD: On-Policy Self-Distillation with Self-Generated Problem Briefs

论文提出 B-OPSD，用自生成问题要点替代标准答案作为特权上下文，在 AIME、HMMT 上优于 OPSD。

[阅读原文](https://arxiv.org/abs/2611.19273)

## 内容

arXiv:2611.19273v2 Announce Type: replace
Abstract: On-Policy Self-Distillation (OPSD) has recently attracted interest because it provides dense teacher guidance without a separate, often larger teacher model. However, OPSD conditions its teacher on ground-truth solutions, which limits its use when such solutions are unavailable. We propose On-Policy Self-Distillation with Self-Generated Problem Briefs (B-OPSD). Using a prompt template, the initial model or a saved student checkpoint generates a problem brief from the question alone. The prompt asks for relevant principles, applicability conditions, and likely pitfalls, but not a final answer or a complete solution. A frozen teacher uses the brief as privileged context to guide the current student's on-policy rollouts through token-level distribution matching. B-OPSD uses no ground-truth solutions during training. Results on AIME 2024, AIME 2025, and HMMT 2025 show that both B-OPSD variants achieve higher average accuracy than OPSD at each of three Qwen3 model sizes. Code is available at https://github.com/ZevineXu/B-OPSD
