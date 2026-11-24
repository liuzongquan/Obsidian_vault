---
title: "EditThinker: Enhancing Image Editors via Iterative Reasoning with a Plug-and-Play VLM"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.05965"
tags: ["EditThinker", "图像编辑", "迭代推理"]
---

# EditThinker: Enhancing Image Editors via Iterative Reasoning with a Plug-and-Play VLM

提出8B模型EditThinker，通过批判-精炼循环迭代改写指令，在多个图像编辑基准上提升四种编辑器评分。

[阅读原文](https://arxiv.org/abs/2512.05965)

## 内容

arXiv:2512.05965v2 Announce Type: replace
Abstract: Image editors can produce realistic images while still failing to satisfy the requested changes. Improving their instruction following requires identifying these failures and translating visual feedback into instructions that the editor can execute. We introduce EditThinker, an 8B vision-language model (VLM) that enhances existing image editors through iterative reasoning while keeping their weights fixed. EditThinker jointly critiques semantic consistency and visual quality, reasons about editing failures, and refines the instruction in a structured response. It interacts with the editor through a Critique-Refine-Repeat loop, providing a plug-and-play interface for feedback-driven editing. Learning effective refinements requires more than imitating plausible expert suggestions: the instructions must work with the capabilities of the underlying editor. We therefore combine supervised fine-tuning on expert demonstrations with reinforcement learning from executed editing outcomes, using format, critic, and edit rewards. To support this training, we construct ThinkEdit-167k, a dataset of 167k step-wise samples with unified supervision for critique, reasoning, and instruction refinement. Across four tested editors, EditThinker improves overall scores on GEdit-Bench-EN, ImgEdit-Bench, RISE-Bench, and KRIS-Bench. Ablations examine the joint model design, data allocation, and training across VLM backbones. In our GEdit round-budget study, refinement achieves higher scores with fewer editor calls than best-of-N selection. We will release our data construction framework, datasets, and models.
