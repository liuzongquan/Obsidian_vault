---
title: "AVA-Encoder: Learning to Represent Videos via Reconstruction-Driven Agentic Self-Evolution"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.12313"
tags: ["AVA-Encoder", "电影知识图谱", "视频生成"]
---

# AVA-Encoder: Learning to Represent Videos via Reconstruction-Driven Agentic Self-Evolution

提出AVA-Encoder把成片反向编码为电影知识图谱并以重建为唯一监督，重建保真度提升20.9个百分点，微调后创作质量提升38.7%。

[阅读原文](https://arxiv.org/abs/2608.12313)

## 内容

arXiv:2608.12313v4 Announce Type: replace-cross
Abstract: Agentic video creation systems remain far from cinematic-grade quality: their underlying models struggle to plan how story, characters, visuals, and sound fit together, and high-quality creation trajectories to learn such planning abilities are scarce. Finished human films embody this knowledge, but in a tightly coupled audiovisual form that agents cannot directly read or manipulate. We propose the Agentic Video "Auto-Encoder" (AVA-Encoder), which works backward from human films, turning them into agent-native video representations with reconstruction itself as the sole supervision. It encodes a film into a Film Knowledge Graph (Film KG) of structured-text nodes, typed dependency edges, and linked multimodal assets, then regenerates the film from this graph with a fixed decoder. Crucially, by distilling reconstruction residuals into textual gradients, AVA-Encoder drives a dual-loop self-evolution: an outer loop autonomously discovers a generalizable encoding strategy entirely from unlabeled videos, while an inner loop refines each video's Film KG at test time. AVA-Encoder improves reconstruction fidelity by 20.9 percentage points over the strongest baseline, and its autonomously learned strategy outperforms a human-tuned strategy using 70% fewer prompt tokens. Our representations drive three downstream breakthroughs: (1) Film KGs enable coordinated graph-based editing and (2) improve one-shot video generation across four open-source frameworks, while (3) fine-tuning agents on our reverse-engineered trajectories boosts video creation quality by 38.7%. We release the framework and a dataset of 500 Film KGs with over 27,000 creation trajectories.
