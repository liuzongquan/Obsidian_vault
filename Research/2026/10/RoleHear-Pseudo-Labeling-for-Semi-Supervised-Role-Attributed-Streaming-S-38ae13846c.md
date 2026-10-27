---
title: "RoleHear: Pseudo-Labeling for Semi-Supervised Role-Attributed Streaming Speech Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33765"
tags: ["RoleHear", "流式ASR", "角色标注"]
---

# RoleHear: Pseudo-Labeling for Semi-Supervised Role-Attributed Streaming Speech Recognition

论文提出RoleHear半监督流水线，让缓存感知流式transducer通过词表内角色token直接输出说话角色，并用离线教师与多模态LLM生成银标签训练。

[阅读原文](https://arxiv.org/abs/2610.33765)

## 内容

arXiv:2610.33765v1 Announce Type: new
Abstract: Streaming automatic speech recognition transcribes at low latency but produces an unattributed word stream, while real-time applications such as customer-service analytics need each word tied to a speaker role. Role attribution is usually a separate stage, either an offline or streaming speaker-diarization model aligned to the words or a text-based large language model applied to the transcript, and role labels for training are scarce. We present RoleHear, a semi-supervised pipeline that makes a single cache-aware streaming transducer emit roles inline through lightweight in-vocabulary role tokens: a fast turn-boundary marker followed by a per-role token a few words later. An offline transducer teacher, fine-tuned into a role-attributed recognizer, relabels unlabeled audio, and a multimodal large language model supplies silver role labels where gold annotations are unavailable. The streaming student is fine-tuned on the mixture in a single pass. Across customer-service calls with gold roles and earnings calls with silver roles, RoleHear attributes roles accurately while preserving transcription quality and narrowing the gap to the offline teacher.
