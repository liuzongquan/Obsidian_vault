---
title: "CT-Navigator: Towards Interpretable and Generalizable CT Understanding through Agentic Perception and Tool-Invocation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29305"
tags: ["CT-Navigator", "Agentic感知", "CT问答"]
---

# CT-Navigator: Towards Interpretable and Generalizable CT Understanding through Agentic Perception and Tool-Invocation

提出CT-Navigator用通用MLLM分层浏览CT并调用放射工具，配合8,904条视觉思维链轨迹训练，CTNavi-Bench准确率79.50%超基线17.59点。

[阅读原文](https://arxiv.org/abs/2611.29305)

## 内容

arXiv:2611.29305v1 Announce Type: new
Abstract: Clinical computed tomography (CT) interpretation inherently requires progressive visual exploration, where radiologists navigate from whole scans to individual slices and regions of interest and interact with external tools when necessary. However, existing 3D medical multimodal large language models (MLLMs) typically connect a specialized 3D visual encoder to a language model, without fully leveraging the native 2D visual and agentic capabilities of generalist MLLMs. Trained on large-scale one-hop CT instruction-following data, these models also have limited ability to perform iterative reasoning and explicitly ground their conclusions in visual evidence, limiting their support for traceable CT interpretation. To solve these problems, we propose \textbf{agentic perception} as an alternative paradigm inspired by radiologists' interpretation workflows. We introduce \textbf{CT-Navigator}, a framework that harnesses generalist MLLMs' 2D visual and agentic capabilities to progressively ground CT interpretation in explicit, traceable visual evidence through hierarchical visual exploration and radiology tool invocation. To build these capabilities, we curate 8,904 visual chain-of-thought (V-CoT) trajectories for cold-start agentic supervised fine-tuning. We then optimize the policy through reinforcement learning on 33,219 questions, with data selection and dynamic rollout sampling prioritizing informative learning signals. Finally, we introduce CTNavi-Bench, a 3D CT visual question answering benchmark comprising 7,000 questions spanning anatomical regions throughout the human body. CT-Navigator achieves 79.50\% accuracy on CTNavi-Bench, surpassing the strongest baseline by 17.59\%, and demonstrates strong generalization across three external CT benchmarks. The code, model, and benchmark will be released on \href{https://github.com/fyb99/ct\_navigator}{GitHub}.
