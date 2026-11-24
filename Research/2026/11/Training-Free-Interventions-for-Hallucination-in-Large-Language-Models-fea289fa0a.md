---
title: "Training-Free Interventions for Hallucination in Large Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29909"
tags: ["幻觉干预", "推理时干预", "综述"]
---

# Training-Free Interventions for Hallucination in Large Language Models

综述116项推理时幻觉干预工作，按证据来源、模型访问与修正任务分类比较。

[阅读原文](https://arxiv.org/abs/2611.29909)

## 内容

arXiv:2611.29909v1 Announce Type: new
Abstract: A frozen language model can give a wrong answer because a fact is unavailable, a reliable passage is ignored, or an unsupported claim survives generation. We review 116 works on inference-time hallucination intervention and its foundations. We trace the development from retrieval and controllable generation to methods that act on input evidence, token scores, internal representations, completed claims, or the decision to answer. For each family we compare its source of evidence, model access, preparation cost, and the task on which a correction can be established. For activation steering, we distinguish estimating a subspace from applying a state-dependent edit and separate interventions on the prompt from those on the generated prefix. Published comparisons show why faithfulness to a source, factual correctness, informativeness, and answer coverage must be measured separately. Applications in time-sensitive question answering, document synthesis, and visual grounding identify when source authority, evidence availability, or capability preservation limits a reported gain.
