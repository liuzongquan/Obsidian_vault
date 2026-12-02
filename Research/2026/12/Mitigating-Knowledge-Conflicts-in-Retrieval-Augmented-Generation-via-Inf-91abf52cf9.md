---
title: "Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01132"
tags: ["CARE", "RAG知识冲突", "表示编辑"]
---

# Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing

提出推理时表示编辑方法CARE，用证据对齐与冲突激活方向缓解RAG知识冲突，在噪声检索QA上优于基线。

[阅读原文](https://arxiv.org/abs/2612.01132)

## 内容

arXiv:2612.01132v1 Announce Type: new
Abstract: Retrieval-Augmented Generation (RAG) has been widely adopted to enable Large Language Models (LLMs) to ground their responses in external knowledge sources. Nonetheless, recent studies show that conflicts between the retrieved external knowledge and the model's parametric knowledge can lead to hallucinatory outputs, and this problem is exacerbated when the retrieved documents contain noise. In this work, we propose Conflict-Aware Representation Editing (CARE), an inference-time representation editing method for improving LLM robustness under noisy knowledge conflict settings. CARE learns a latent editing direction from intermediate representations associated with evidence-aligned and conflict-associated erroneous generations, and uses this direction to mitigate conflict-associated activation patterns during inference. We evaluate CARE across Question Answering (QA) benchmarks and LLMs, showing improvements over retrieval-based and conflict-mitigation baselines, especially under noisy retrieval conditions.
