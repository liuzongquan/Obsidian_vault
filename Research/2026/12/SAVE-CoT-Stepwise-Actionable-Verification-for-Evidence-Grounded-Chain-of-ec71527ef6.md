---
title: "SAVE-CoT: Stepwise Actionable Verification for Evidence-Grounded Chain-of-Thought"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01797"
tags: ["SAVE-CoT", "视觉思维链", "证据验证"]
---

# SAVE-CoT: Stepwise Actionable Verification for Evidence-Grounded Chain-of-Thought

提出免训练视觉CoT框架SAVE-CoT，以迭代证据评估、步骤验证和逐步绑定抑制幻觉；在五个VQA基准和四个骨干上优于基线。

[阅读原文](https://arxiv.org/abs/2612.01797)

## 内容

arXiv:2612.01797v1 Announce Type: new
Abstract: Visually grounded Chain-of-Thought (CoT) grounds the intermediate reasoning steps of Vision-Language Models (VLMs) in visual evidence to advance Visual Question Answering (VQA). However, current approaches focus on either tight step-evidence binding structure or actionable evidence acquisition, failing to integrate them. Although leveraging their complementarity is promising, we further identify two critical challenges for such integration: (i) Evidence Insufficiency, where stepwise binding could instead amplify reasoning hallucination when evidence sufficiency cannot be ensured; and (ii) Step Hallucination, where the risk of hallucination accumulates despite the presence of high-quality evidence. Accordingly, we propose SAVE-CoT, a training-free visually grounded CoT framework that treats each step as a pending "claim" that must be verified with sufficient evidence. SAVE-CoT comprises (1) Iterative Evidence Evaluation (IEE) that evaluates and refines the evidence sufficiency, theoretically rejecting noisy evidence; (2) Rigorous Step Verification (RSV) that examines the validity of each pending step, theoretically suppressing the cumulative hallucinations; and (3) Stepwise Verified Binding (SVB) that interleaves each verified step with sufficient evidence to integrate the complementary strengths. Experiments across five VQA benchmarks, four backbones, and a variety of metrics confirm that SAVE-CoT significantly outperforms the baselines across different aspects.
