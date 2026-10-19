---
title: "Star Light, Star Bright: Can Multimodal Models Parse an Astronomy Visual Question Answering Dataset Right?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22474"
tags: ["天文VQA", "多模态评测", "数据集"]
---

# Star Light, Star Bright: Can Multimodal Models Parse an Astronomy Visual Question Answering Dataset Right?

构建2001幅天文图、47357题的天文VQA数据集并测试低成本多模态模型，发现域内问题准确率普遍偏低。

[阅读原文](https://arxiv.org/abs/2610.22474)

## 内容

arXiv:2610.22474v1 Announce Type: new
Abstract: Figures are essential for scientific communication, and the field of Visual Question Answering (VQA) aims to test the figure understanding capabilities of large multimodal models (LMMs). Here, we investigate the accuracy of several low-cost LMMs on domain-specific VQA tasks for astronomical images of the sky. As instrument for this task we build a domain-specific VQA dataset comprising 2001 partially-synthetic figures divided evenly between contour plots, real telescope images drawn from NASA's SkyView, and "fake" sky images which share the axes and angular scales of the real images but draw their colors from a gaussian mixture model, alongside 47357 questions. Each figure is released as pristine and with realistic page-aging degradations mimicking the historical astronomical corpus. Testing three low-cost proprietary LMMs, we find models frequently fail to answer domain-specific questions at high accuracy. An initial comparison with 104 human-verified, astrometrically tagged figures from historical journal publications shows similar median errors in angular extent. All code is available on GitHub: https://github.com/jnaiman/SkyImagesWASP2026 and dataset is available on HuggingFace: https://huggingface.co/datasets/ReadingTimeMachine/astro\_sky\_image\_vqa.
