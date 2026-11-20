---
title: "When Safety Rationales Hallucinate: Diagnosing and Grounding Multimodal Safety Guards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25793"
tags: ["TCG-RL", "安全理由幻觉", "多模态护栏"]
---

# When Safety Rationales Hallucinate: Diagnosing and Grounding Multimodal Safety Guards

研究多模态安全护栏的理由幻觉，提出TCG-RL仅在提升证据接地时奖励工具使用。

[阅读原文](https://arxiv.org/abs/2611.25793)

## 内容

arXiv:2611.25793v1 Announce Type: new
Abstract: Multimodal safety guards increasingly generate rationales alongside safety predictions, yet whether these rationales are reliable remains largely unexplored. We systematically study \*rationale hallucination\* from two perspectives: visual rationale hallucination, where rationales contain unsupported visual facts, and safety attribution hallucination, where grounded content is assigned an incorrect safety interpretation. Across rationale-generation methods, multiple vision-language backbones, and safety datasets, we find that rationale hallucination is widespread and does not consistently diminish with higher classification accuracy or increased model scale. Further analysis of the Think-with-Image paradigm shows that hallucination is concentrated in fine-grained attributes and relations, while visual tools are often invoked infrequently or without sufficient spatial focus. Based on these findings, we propose \*Tool-Contrastive Grounding Reinforcement Learning\* (TCG-RL), which rewards tool use only when it improves rationale grounding over a tool-free reference. TCG-RL substantially reduces rationale hallucination while maintaining competitive safety prediction performance. By revealing the gap between prediction correctness and rationale reliability, our study motivates a shift in multimodal safety guarding from outcome-only evaluation toward safety decisions that are both accurate and verifiably grounded.
