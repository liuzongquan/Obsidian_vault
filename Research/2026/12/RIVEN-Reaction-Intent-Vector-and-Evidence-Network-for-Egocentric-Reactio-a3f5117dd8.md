---
title: "RIVEN: Reaction Intent Vector and Evidence Network for Egocentric Reaction Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02003"
tags: ["RIVEN", "第一人称", "反应动作生成"]
---

# RIVEN: Reaction Intent Vector and Evidence Network for Egocentric Reaction Motion Generation

提出第一人称反应动作生成任务与RIVEN模型，从视频片段与指令生成佩戴者3D全身动作。

[阅读原文](https://arxiv.org/abs/2612.02003)

## 内容

arXiv:2612.02003v1 Announce Type: new
Abstract: Egocentric reaction motion generation requires predicting how a camera wearer may physically respond to an observed event, rather than recognizing the event or synthesizing motion from an explicit action description. We study this task with real first-person videos that end before the reaction begins. Given such a clip and a fixed, sample-independent instruction, the goal is to generate a plausible 3D whole-body reaction for the wearer. Existing datasets provide incomplete supervision: egocentric benchmarks focus on action labels, text-to-motion assumes the action is given, and reaction datasets are third-person or synthetic. We introduce EgoReReal, 2,280 video-text-motion triples from 754 source groups across five everyday scenarios. Each clip is paired with a human-written reaction description and motion captured from a performer reenacting the described response, represented in HumanML3D features. We propose RIVEN, which extracts prompt-end hidden states from a vision-language model (VLM) and converts them into two conditioning pathways: a Reaction Intent Vector (RIV) used as a global prefix, and an Addressable Evidence Memory (AEM) that each decoding layer can query. A residual VQ-VAE and a masked-residual transformer generate motion under these conditions. On a source-disjoint split, RIVEN achieves the lowest FID under our in-domain evaluator and improves R@1/R@2/R@3 over HERO and adapted text-to-motion baselines; gains over NOUS on retrieval are smaller. In a blind study, RIVEN outperforms HERO and NOUS on plausibility and realism. Ablations show that combining both pathways outperforms either alone, and hidden-state conditioning outperforms generated text. Code and data will be released.
