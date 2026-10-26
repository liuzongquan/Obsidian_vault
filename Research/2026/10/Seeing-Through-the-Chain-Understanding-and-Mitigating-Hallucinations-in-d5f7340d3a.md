---
title: "Seeing Through the Chain: Understanding and Mitigating Hallucinations in Multimodal Large Reasoning Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.03380"
tags: ["C3PO", "多模态幻觉", "偏好优化"]
---

# Seeing Through the Chain: Understanding and Mitigating Hallucinations in Multimodal Large Reasoning Models

发现推理机制加剧多模态模型语言先验，提出CoT压缩与对比偏好优化框架C3PO持续降低幻觉。

[阅读原文](https://arxiv.org/abs/2602.03380)

## 内容

arXiv:2602.03380v3 Announce Type: replace
Abstract: While multimodal reasoning models (MLRMs) have exhibited impressive capabilities, they remain prone to hallucinations, and effective solutions are still underexplored. In this paper, we experimentally analyze the hallucination cause and propose C3PO, a training-based mitigation framework comprising \textbf{C}hain-of-Thought \textbf{C}ompression and \textbf{C}ontrastive \textbf{P}reference \textbf{O}ptimization. Firstly, we identify that introducing reasoning mechanisms exacerbates models' reliance on language priors while overlooking visual inputs, which can produce CoTs with reduced visual cues but redundant text tokens. To this end, we propose to selectively filter redundant thinking tokens for a more compact and signal-efficient CoT representation that preserves task-relevant information while suppressing noise. In addition, we observe that the quality of the reasoning trace largely determines whether hallucination emerges in subsequent responses. To leverage this insight, we introduce a reasoning-enhanced preference tuning scheme that constructs training pairs using high-quality AI feedback. We further design a multimodal hallucination-inducing mechanism that elicits models' inherent hallucination patterns via carefully crafted inducers, yielding informative negative signals for contrastive correction. We provide theoretical justification for the effectiveness and demonstrate consistent hallucination reduction across diverse MLRMs and benchmarks.
