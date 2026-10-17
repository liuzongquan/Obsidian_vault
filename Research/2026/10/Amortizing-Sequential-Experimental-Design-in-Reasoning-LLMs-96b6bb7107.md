---
title: "Amortizing Sequential Experimental Design in Reasoning LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20832"
tags: ["贝叶斯实验设计", "信息增益", "Twenty Questions"]
---

# Amortizing Sequential Experimental Design in Reasoning LLMs

用信息增益奖励训练LLM的序贯实验设计推理，在二十问与临床对话基准上见效。

[阅读原文](https://arxiv.org/abs/2610.20832)

## 内容

arXiv:2610.20832v1 Announce Type: cross
Abstract: Despite their extensive pretraining knowledge and strong reasoning capabilities, large language models (LLMs) struggle to adaptively gather information in experimental design tasks. We study how to amortize sequential Bayesian experimental design (BED) into an LLM by explicitly training the reasoning that guides action selection using information-gain rewards. Our approach specifies the experimental generative model independently of the LLM's own beliefs, allowing us to optimize expected information gain under a model of our choosing. We investigate the design choices for amortization, including alternative generative-model constructions, reward estimation, hypothesis-space specification, multi-step objectives, and computational costs relative to training- and inference-time BED baselines. On Twenty Questions, the resulting policies improve information acquisition and task performance, outperform inference- and training-time BED baselines at substantially lower computational cost, and generalize to unseen categories. We further demonstrate positive transfer from Twenty Questions training to Medi-Q, a real-world clinical dialogue benchmark. These results suggest that information gathering can be learned as a generalizable reasoning skill in LLMs.
