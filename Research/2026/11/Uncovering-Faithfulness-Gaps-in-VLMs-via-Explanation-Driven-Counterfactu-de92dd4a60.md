---
title: "Uncovering Faithfulness Gaps in VLMs via Explanation-Driven Counterfactual Testing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.17953"
tags: ["EDCT-Bench", "VLM忠实性", "反事实测试"]
---

# Uncovering Faithfulness Gaps in VLMs via Explanation-Driven Counterfactual Testing

提出EDCT反事实测试协议与EDCT-Bench，揭示VLM解释与其引用视觉证据不一致。

[阅读原文](https://arxiv.org/abs/2609.17953)

## 内容

arXiv:2609.17953v2 Announce Type: replace-cross
Abstract: Vision-Language Models (VLMs) can produce Natural Language Explanations (NLEs) that sound plausible yet remain inconsistent with the visual evidence they cite. We present Explanation-Driven Counterfactual Testing (EDCT), an intervention-based protocol that extracts visual concepts cited in a model's explanation, applies verified minimal edits to them, and tests whether the resulting answer and explanation remain consistent with the edited image. Using this protocol, we create EDCT-Bench, a comprehensive benchmark spanning three complementary domains: knowledge-intensive visual question answering (OK-VQA), safety-critical driving (DriveLM), and 3D spatial reasoning (3DSRBench). Across the evaluated VLMs, EDCT reveals substantial faithfulness gaps, with models frequently producing responses inconsistent with verified visual changes. Finally, our fine-tuning study suggests that EDCT-generated counterfactuals provide high-impact training signals.
