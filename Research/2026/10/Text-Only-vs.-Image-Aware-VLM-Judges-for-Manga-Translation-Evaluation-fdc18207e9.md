---
title: "Text-Only vs. Image-Aware VLM Judges for Manga Translation Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17908"
tags: ["漫画翻译", "VLM评估", "图像感知"]
---

# Text-Only vs. Image-Aware VLM Judges for Manga Translation Evaluation

用同一VLM作文本与图像感知评判，发现加入页面图像可提升漫画翻译视觉依赖降级检测。

[阅读原文](https://arxiv.org/abs/2610.17908)

## 内容

arXiv:2610.17908v1 Announce Type: new
Abstract: In manga translation, visual context outside speech-bubble text, including speaker identities, referents, and scene tone, is depicted in page images, making it natural to refer to images during translation evaluation. However, most conventional manga translation evaluations rely solely on text-only automatic metrics, leaving the impact of image input insufficiently explored. We propose a practical validation framework that employs the same vision-language model (VLM) as both a text-only judge (TOJ) and an image-aware judge (IAJ) to investigate evaluation divergences associated with image-aware evaluation procedures. We use a Japanese-English manga dataset of official translations aligned at the page and speech-bubble levels. First, adding page images to TOJ improved the primary VLM's detection of deliberately injected, visually dependent degradations. Second, we analyzed evaluation divergences between TOJ and IAJ, finding different error counts and error-category distributions. Human verification did not reveal a consistent preference between TOJ and IAJ.
