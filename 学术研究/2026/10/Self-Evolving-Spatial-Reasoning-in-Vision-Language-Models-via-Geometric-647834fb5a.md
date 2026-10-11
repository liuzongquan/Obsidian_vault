---
title: "Self-Evolving Spatial Reasoning in Vision Language Models via Geometric Logic Consistency"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 82
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.18162"
tags: ["SAGE", "空间推理", "几何演化"]
---

# Self-Evolving Spatial Reasoning in Vision Language Models via Geometric Logic Consistency

提出SAGE自演化框架，通过对偶操作与GRPO训练提升VLM空间推理鲁棒性。

[阅读原文](https://arxiv.org/abs/2605.18162)

## 内容

arXiv:2605.18162v2 Announce Type: replace-cross
Abstract: Vision-Language Models (VLMs) have made striking progress, yet their spatial reasoning remains fragile. Models that answer an original input correctly can still fail under valid transformations with predictable answer mappings, revealing a gap between instance-level correctness and robust spatial reasoning. To address this, we propose Spatial Alignment via Geometric Evolution (SAGE), a self-evolving framework that improves robust spatial reasoning through geometric and linguistic duality operations. SAGE incorporates duality consistency into GRPO training, encouraging models to produce coherent answers across original and transformed inputs. SAGE co-evolves duality generation and solution, allowing the model to continually expose and address its own reasoning weaknesses. A dynamic operation pool identifies challenging operations and retires mastered ones, keeping training focused on informative duality signals. SAGE is model-agnostic, data-efficient compared to prior post-training methods, and can be applied as a lightweight adaptation stage to any existing VLM. Experiments on video and spatial reasoning benchmarks demonstrate consistent improvements over strong baselines and enhanced generalization to unseen data.
