---
title: "Investigating Soft Evasive Refusal in LLMs: Distractors Push Models Toward a Steerable Direction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02348"
tags: ["软回避拒绝", "多跳问答", "引导向量"]
---

# Investigating Soft Evasive Refusal in LLMs: Distractors Push Models Toward a Steerable Direction

研究LLM软回避拒绝现象，发现内部方向可预测该行为，干扰段落会显著提高发生率。

[阅读原文](https://arxiv.org/abs/2612.02348)

## 内容

arXiv:2612.02348v1 Announce Type: new
Abstract: Even when every supporting passage is in context, language models sometimes leave multi-hop questions unanswered, claiming information is missing, listing steps they never carry out, or staying vague.We call this behavior soft evasive refusal (SER).Accuracy and refusal-phrase detection miss SER, which leaves open how it arises inside the model and what triggers it. We investigate SER in Llama-3.1-8B-Instruct on MUSIQUE through its internal state before it answers. A judge labels natural responses as SER or diligent, and the difference between the two groups' internal states defines the SER direction. We find that SER is visible before the model writes, as this direction predicts SER on new questions and steering along it raises SER far more than a random direction of the same size. The readout replicates on 180 further questions and in Gemma-2-9B and Llama-3.2-3B, and it still predicts wrong answers when the prompt forbids claims of missing information. Without steering, four distractor paragraphs push the model toward the direction and raise SER on 150 questions from 19% to 31%, whereas filler text of the same length does neither. Distraction can therefore stop a model from attempting an answer, in addition to corrupting its reasoning. Failures caused by distractors are fragile, as steering away and other perturbations repair many of them. The direction also shares a component with justified abstention, which means that any repair of SER must separate the two.
