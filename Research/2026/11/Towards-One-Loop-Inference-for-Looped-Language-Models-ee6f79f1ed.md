---
title: "Towards One-Loop Inference for Looped Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37142"
tags: ["循环语言模型", "单环推理", "五倍加速"]
---

# Towards One-Loop Inference for Looped Language Models

提出用轻量预测器从首个循环输出估计最终状态，在循环GPT-BERT上降低损失并获得约5倍前向加速。

[阅读原文](https://arxiv.org/abs/2611.37142)

## 内容

arXiv:2611.37142v1 Announce Type: cross
Abstract: Looped language models refine predictions through repeated hidden-state updates, but serial loops make inference costly. Can the effect of many loops be recovered with far fewer? We propose a paradigm in which a lightweight predictor uses the first native loop's output to estimate the final state for direct readout or the penultimate state for a final native loop to improve agreement with full-loop outputs. We provide conditions for reconstructing late states and a criterion for when to use the final native loop. On Looped GPT-BERT, keeping only the first and final loops lowers WikiText-2 loss and yields roughly a fivefold GPU forward speedup over the original twelve loops. Across four architectures, at most two native loops bring accuracy within three percentage points of the three-loop baseline in all 12 settings, with a $1.34$--$1.50\times$ GPU forward speedup on text continuation when the final loop is retained. On a synthetic task for studying chain-of-thought performance, applying Inkling's final loop to a predicted state raises the number of correct answers from 77 to 115 out of 128. These results support using predictors with frozen pretrained looped models to reduce the number of loops with comparable or better performance.
