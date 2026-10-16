---
title: "REKI: Registering Knowledge in VLAs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 87
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22178"
tags: ["REKI", "2.4B VLA", "寄存器记忆"]
---

# REKI: Registering Knowledge in VLAs

发布2.4B VLA模型REKI，公开数据预训练，在LIBERO-Plus等基准接近两倍规模模型。

[阅读原文](https://arxiv.org/abs/2610.22178)

## 内容

arXiv:2610.22178v1 Announce Type: cross
Abstract: We introduce REKI, a 2.4B vision-language-action model (VLA) pretrained exclusively on public data that sets a new Pareto frontier between performance and model size: on LIBERO-Plus, RoboTwin Clean2Rand and RoboCasa365, it is outperformed only by models about twice its size. REKI consists of a vision-language model (VLM) followed by a flow-matching action expert, and is pretrained on a curated mixture of public robot, egocentric human and vision-language data. Additionally, we endow it with a memory that gives the policy access to its recent past at negligible cost: a few register tokens in the action expert summarise the output of the VLM at each frame and persist in the expert's cache. This memory improves success in simulation and on real robots, and makes oscillations between poses about four times rarer. REKI uses a simple model design and training paradigm, and is optimised to be efficient at training and inference. We release the full code across data curation, training, inference and evaluation, deployment, and all pretrained and finetuned model weights: https://github.com/kyutai-labs/reki.
