---
title: "ManiVid: Unified and Explainable Manipulation Analysis of Videos via MLLMs"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30934"
tags: ["ManiVid", "视频伪造分析", "MLLM"]
---

# ManiVid: Unified and Explainable Manipulation Analysis of Videos via MLLMs

提出统一可解释视频篡改分析任务与数据集ManiVid-38K，及融合取证证据的框架ManiVidLens。

[阅读原文](https://arxiv.org/abs/2609.30934)

## 内容

arXiv:2609.30934v2 Announce Type: replace
Abstract: Rapid advances in AI-generated videos have increased the risks posed by deceptive video manipulation. Unlike fully synthetic videos, manipulated videos retain most source content and alter only localized regions, making forensic analysis particularly challenging. Existing video forgery research faces two limitations in data and methodology: (1) high-quality datasets and benchmarks tailored to manipulated videos remain scarce, and (2) multimodal large language models extend forgery analysis beyond binary classification but struggle to exploit low-level forensic cues and to provide precise pixel-level grounding. To address both, we introduce ManiVid, a unified forensic analysis task covering forgery detection, artifact grounding, and anomaly explanation for manipulated videos. We construct ManiVid-38K, the first dataset to combine paired, open-vocabulary localized manipulations of general videos with authenticity labels, forgery masks, and anomaly explanations. It comprises about 19K manually verified real-fake video pairs, mostly at 1080P resolution, produced by 15 recent generation models under two paradigms. We sample 1K pairs for ManiVidBench, balanced across six manipulation types and generation models for fair evaluation. We further propose ManiVidLens, a unified framework for explainable video forgery analysis. Its Forensic Evidence Router supplies shared low-level forensic evidence to both multimodal reasoning and video segmentation, and its Prompt Distill Module converts grounding states into semantic and geometric prompts while distilling spatial priors for mask decoding and full-video propagation. ManiVidLens outperforms the strongest competing methods in artifact grounding (0.407 vs. 0.336 mIoU; 0.422 vs. 0.348 J&F) and anomaly explanation (0.593 vs. 0.252 ROUGE-L; 0.796 vs. 0.710 CSS). Its forgery detection remains comparable to dedicated classifiers (0.920 Acc; 0.919 F1).
