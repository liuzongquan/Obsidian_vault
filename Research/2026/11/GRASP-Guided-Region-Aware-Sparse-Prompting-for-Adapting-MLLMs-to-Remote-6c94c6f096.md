---
title: "GRASP: Guided Region-Aware Sparse Prompting for Adapting MLLMs to Remote Sensing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.17089"
tags: ["GRASP", "遥感VQA", "参数高效微调"]
---

# GRASP: Guided Region-Aware Sparse Prompting for Adapting MLLMs to Remote Sensing

提出引导式区域感知稀疏提示GRASP，用问题引导稀疏融合过滤背景噪声，遥感VQA上保持高参数效率。

[阅读原文](https://arxiv.org/abs/2601.17089)

## 内容

arXiv:2601.17089v2 Announce Type: replace
Abstract: In recent years, Multimodal Large Language Models (MLLMs) have made significant progress in visual question answering tasks. However, directly applying existing fine-tuning methods to remote sensing (RS) images often leads to issues such as overfitting on background noise or neglecting target details. This is primarily due to the large-scale variations, sparse target distributions, and complex regional semantic features inherent in RS images. These challenges limit the effectiveness of MLLMs in RS tasks. To address these challenges, we propose a parameter-efficient fine-tuning (PEFT) strategy called Guided Region-Aware Sparse Prompting (GRASP). GRASP introduces spatially structured soft prompts associated with spatial blocks extracted from a frozen visual token grid. Through a question-guided sparse fusion mechanism, GRASP dynamically aggregates task-specific context into a compact global prompt, enabling the model to focus on relevant regions while filtering out background noise. Extensive experiments on multiple RSVQA benchmarks show that GRASP achieves competitive performance compared to existing fine-tuning and prompt-based methods while maintaining high parameter efficiency.
