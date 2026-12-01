---
title: "Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39624"
tags: ["DTT", "视频LLM安全", "越狱防御"]
---

# Sparse Evidence, Decoupled Decisions: Task-Completion Attacks and Decision-Aligned Defenses for Video LLMs

揭示视频LLM内部安全崩塌源于首token决策，用小型LoRA适配器DTT显著降低有害回答。

[阅读原文](https://arxiv.org/abs/2611.39624)

## 内容

arXiv:2611.39624v1 Announce Type: cross
Abstract: Internal safety collapse, in which a text LLM completes a benign task whose only valid output is harmful, is a failure of request-form safety training. We migrate it to video: our ISC-G construction carries the harmful query as a data field of a benign record frame and asks the model to complete the record. The migration is not cosmetic, because the video channel adds failure mechanisms that the text setting cannot express. We study ISC-G across five open video LLMs and locate its cause. The models do not lack a harm representation: on a small matched set, their own neutral yes/no probe ranks harmful inputs above benign twins almost perfectly. The failure lies in the \emph{decision} that maps this representation to the first generated token. This decision is calibrated for request-form inputs, so it does not follow the probe when harm arrives as task data. We propose Decision-Token Tuning (DTT), a small LoRA adapter that trains this first-token decision on a few dozen labeled harmful and benign examples. On a held-out battery of several hundred attacks over five query distributions, under greedy decoding DTT leaves no harmful response on any model on three of them. On JailbreakV-28K it leaves 2 of 200 on one model, and on StrongREJECT, whose prompts lie outside the training behavior distribution, it leaves 8 of 200, with none on the other models; benign completion and dual-use detail are preserved. A matched refusal fine-tune leaves harmful and off-task responses, and a training-free logit bias leaves packaged content. Both controls show that the object to train is the decision, not the representation. Code is available at https://github.com/fzjcdt/iscg-dtt.
