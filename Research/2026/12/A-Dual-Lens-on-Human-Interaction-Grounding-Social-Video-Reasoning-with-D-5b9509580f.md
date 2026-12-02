---
title: "A Dual Lens on Human Interaction: Grounding Social Video Reasoning with Dense Gaze Dynamics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01202"
tags: ["SocialDualis", "注视动态", "社交推理"]
---

# A Dual Lens on Human Interaction: Grounding Social Video Reasoning with Dense Gaze Dynamics

提出双表示框架SocialDualis，将密集注视动态建模与多模态社交推理联合训练，并发布DualisBench数据集。

[阅读原文](https://arxiv.org/abs/2612.01202)

## 内容

arXiv:2612.01202v1 Announce Type: cross
Abstract: Understanding social interactions requires connecting fine-grained perception of non-verbal cues with high-level social reasoning. Gaze is a particularly informative cue, grounding spoken references and indicating speaker and listener attention. However, existing gaze estimation models primarily focus on vision-based localization without supporting language-based social reasoning, while multimodal large language models (MLLMs) reason about social interactions without explicitly modeling continuous gaze dynamics. We introduce SocialDualis, a dual-representation framework that bridges the gap between dense gaze modeling and multimodal social reasoning: an MLLM captures the query and broader social context, while a dedicated gaze pathway conditioned on the MLLM's latent representation predicts continuous gaze dynamics from video. Through joint training with gaze and social QA supervision, the two pathways share contextual information while preserving their complementary roles. To train and evaluate gaze localization and temporal dynamics, we introduce DualisBench, a dataset of dense gaze annotations on 217K video frames of multi-person interactions. Experiments across DualisBench, gaze benchmarks, and broader social QA datasets demonstrate that SocialDualis achieves competitive gaze localization and gaze dynamic prediction, while improving performance on social reasoning tasks.
