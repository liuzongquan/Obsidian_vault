---
title: "AutoMV: An Automatic Multi-Agent System for Music Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.12196"
tags: ["AutoMV", "多智能体", "M2VBench"]
---

# AutoMV: An Automatic Multi-Agent System for Music Video Generation

提出免训练多智能体AutoMV，由编剧与导演智能体规划全曲MV，并构建M2VBench专家评测基准。

[阅读原文](https://arxiv.org/abs/2512.12196)

## 内容

arXiv:2512.12196v2 Announce Type: replace-cross
Abstract: Turning a full song into a music video (MV) requires interpreting its lyrics, which are often metaphorical, multilingual, and repeated across choruses, together with its musical character, and laying the resulting imagery out along the song's structure. Existing music-to-video systems produce short clips or audio-reactive visuals and make little use of lyric meaning. We present AutoMV, a training-free multi-agent framework in which LLM Screenwriter and Director agents plan a full-song visual narrative from time-aligned lyrics and music analysis, keep characters consistent through a shared character bank, and route each shot to cinematic or lip-sync rendering with verification. To evaluate full-song MVs, we build M2VBench: 30 released songs paired with their official MVs, objective audio--visual metrics, and a 12-criterion rubric rated by music-industry experts. Expert evaluation shows that AutoMV outperforms other baselines, although a gap remains to human-produced MVs. Ablation studies highlight the importance of time-aligned lyrics for musical theme alignment and storytelling. We further find that the selected multimodal judge, guided by our evaluation rubric, recovers the expert ranking of automatic systems, with some discrepancies in fine-grained assessments.
