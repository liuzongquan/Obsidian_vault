---
title: "Why Does Deepfake Detection Fail in the Real World? A Comprehensive Study and Dataset"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35896"
tags: ["DeepFake-MIX", "深伪检测", "真实场景"]
---

# Why Does Deepfake Detection Fail in the Real World? A Comprehensive Study and Dataset

构建DeepFake-MIX真实场景深伪基准，发现检测器在社交平台内容上性能大幅下降。

[阅读原文](https://arxiv.org/abs/2611.35896)

## 内容

arXiv:2611.35896v1 Announce Type: cross
Abstract: The rapid evolution of deepfake technologies, particularly with the emergence of advanced AIGC models, erodes digital trust and is even weaponized for fraud and harassment. Although state-of-the-art detectors report high detection accuracy, they often fail in many real-world scenarios. This failure stems from a fundamental disconnect between controlled laboratory datasets and the ``in-the-wild'' characteristics of online content. To dissect this failure, we conduct a comprehensive study of real-world deepfakes. We present {DeepFake-MIX}, a comprehensive and challenging benchmark curated from 50,000+ video clips. The dataset uniquely incorporates: 1) content from major social platforms (TikTok, YouTube, etc.) with native disturbances, and 2) a diverse ecosystem of 26 AIGC-driven forgery techniques. Our evaluations reveal that current detectors, despite achieving near-perfect scores on existing datasets like FF++ (99.6\%). See their performance plummet heavily on DeepFake-MIX's collection of trending deepfakes from the real world, exposing critical vulnerabilities. Moreover, we study the detectors' behavior with different factors, e.g., occlusions, lighting, head positions and motions, etc. Our findings may provide the research community with a crucial diagnostic framework and a public dataset to build and validate the next generation of deepfake detectors that are robust to real-world challenges, which is a critical step towards mitigating the adverse social impacts of malicious AI-generated content.
