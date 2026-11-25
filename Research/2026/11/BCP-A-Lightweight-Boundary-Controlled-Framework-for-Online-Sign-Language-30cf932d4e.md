---
title: "BCP: A Lightweight Boundary-Controlled Framework for Online Sign Language Recognition and Translation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32471"
tags: ["BCP", "手语翻译", "在线识别"]
---

# BCP: A Lightweight Boundary-Controlled Framework for Online Sign Language Recognition and Translation

提出BCP轻量边界控制框架，将离线手语模型转为在线识别与翻译，参数量增加不足0.1%。

[阅读原文](https://arxiv.org/abs/2611.32471)

## 内容

arXiv:2611.32471v1 Announce Type: new
Abstract: Online sign language recognition (SLR) and translation (SLT) incrementally produce gloss sequences or natural language text from sign video as it arrives, a capability essential for real-time communication and live captioning. However, powerful pretrained offline models cannot be directly deployed in this setting, while existing online methods typically retrain the entire model on simulated streaming prefixes constructed from offline videos, incurring high costs. To address this challenge, we propose Boundary-Controlled Prefix Commit (BCP), a unified lightweight framework that converts pretrained offline methods into online counterparts for sign-to-gloss (S2G), sign-to-text (S2T), and sign-to-gloss-to-text (S2G2T). Specifically, BCP freezes the pretrained model and introduces a lightweight boundary adapter that decides when to commit, supervised by Connectionist Temporal Classification (CTC) alignments from a pretrained SLR model, without any human annotation. At inference, a Boundary-Controlled Wait-K Output Policy then decides what to commit via prefix voting, yielding adaptive burst commits while preserving the output progress of the base Wait-K schedule. Experiments on PHOENIX-2014T and CSL-Daily across four offline methods show that BCP, with less than 0.1% additional trainable parameters per offline method, achieves a strong quality-latency trade-off on S2T and remains competitive on S2G and S2G2T.
