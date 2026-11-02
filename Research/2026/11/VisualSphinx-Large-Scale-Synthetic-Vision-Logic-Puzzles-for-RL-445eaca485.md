---
title: "VisualSphinx: Large-Scale Synthetic Vision Logic Puzzles for RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2505.23977"
tags: ["VisualSphinx", "视觉逻辑", "合成数据"]
---

# VisualSphinx: Large-Scale Synthetic Vision Logic Puzzles for RL

VisualSphinx用规则到图像合成管线生成大规模视觉逻辑谜题，GRPO训练后VLM在逻辑及代数、算术、几何推理上提升。

[阅读原文](https://arxiv.org/abs/2505.23977)

## 内容

arXiv:2505.23977v2 Announce Type: replace-cross
Abstract: Vision language models (VLMs) are expected to perform effective multimodal reasoning and make logically coherent decisions, which is critical to tasks such as diagram understanding and spatial problem solving. However, current VLM reasoning lacks large-scale and well-structured training datasets. To bridge this gap, we propose VisualSphinx, a first-of-its-kind large-scale synthetic visual logical reasoning training dataset. To tackle the challenge of image synthesis with grounded answers, we propose a rule-to-image synthesis pipeline that extracts and expands puzzle rules from seed questions and generates executable rendering programs for puzzle assembly. Using standard GRPO with binary correctness rewards as a validation recipe, experiments show that VLMs trained on VisualSphinx benefit from the logical coherence and readability of our dataset and exhibit improved performance on logical reasoning tasks. The enhanced reasoning capabilities developed from VisualSphinx also benefit other reasoning tasks such as algebraic reasoning, arithmetic reasoning and geometry reasoning.
