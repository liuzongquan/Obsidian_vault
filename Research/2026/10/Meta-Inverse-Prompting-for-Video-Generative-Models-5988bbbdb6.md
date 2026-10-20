---
title: "Meta Inverse Prompting for Video Generative Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24965"
tags: ["MVIP", "逆提示", "视频生成"]
---

# Meta Inverse Prompting for Video Generative Models

提出视频逆提示框架MVIP，用元学习学得时间维度的meta-prompt，免测试时迭代优化即可从视频恢复文本条件。

[阅读原文](https://arxiv.org/abs/2610.24965)

## 内容

arXiv:2610.24965v1 Announce Type: new
Abstract: Recent advances in video generative models have enabled flexible conditional generation and editing pipelines, such as text-to-video, image-to-video, and reference-guided synthesis. However, these workflows are inherently one-directional, mapping conditions to videos without providing a mechanism to invert this process. In complex media production settings, the ability to recover controllable textual conditions from a given video is highly desirable, yet remains underexplored. While inverse prompting has been studied for image generation, directly extending these approaches to video is challenging due to the need to capture temporal dynamics beyond static appearance, as well as the substantial computational cost of per-video optimization. In this work, we propose the first practical framework for efficient video inverse prompting. Specifically, we formulate inverse prompting as a meta-learning problem and introduce Meta Video Inverse Prompting (MVIP), which learns a meta-prompt optimized over temporal dimensions to enable fast and effective prompt inference. Our approach amortizes the inversion process, eliminating the need for costly iterative optimization at test time. Experimental results demonstrate that MVIP recovers higher-quality inverse prompts with significantly improved reconstruction fidelity compared to image-based inversion and iterative captioning baselines, while achieving substantial gains in efficiency. Code and video results are available at https://ueriniuno.github.io/mvip-page/.
