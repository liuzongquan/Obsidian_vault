---
title: "Boston Bowel Preparation Scale-Guided Semantic Priors for Prompt-Free Fecal Segmentation in Colonoscopy Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01054"
tags: ["BBPS-PriSeg", "结肠镜图像", "语义先验"]
---

# Boston Bowel Preparation Scale-Guided Semantic Priors for Prompt-Free Fecal Segmentation in Colonoscopy Images

提出BBPS-PriSeg，将Boston肠道准备评分转为语义先验实现免提示的结肠镜粪便分割，Dice由91.46%提升至92.56%。

[阅读原文](https://arxiv.org/abs/2612.01054)

## 内容

arXiv:2612.01054v1 Announce Type: new
Abstract: Automatic fecal segmentation in colonoscopy images is important for bowel preparation assessment, image quality control, invalid-frame filtering, and downstream computer-aided diagnosis. Existing studies usually formulate bowel cleanliness analysis as image-level grading or rely mainly on local visual features for segmentation, leaving clinically meaningful global cleanliness information underused for pixel-level delineation. We propose BBPS-PriSeg, a deployment-oriented automatic fecal segmentation framework that converts the Boston Bowel Preparation Scale (BBPS) from an image-level clinical score into a semantic prior for segmentation. The framework jointly models ordinal bowel-preparation cleanliness semantics and feces-presence semantics, and transforms them into sparse and dense conditioning priors for mask decoding. Unlike box-prompt-based segmentation, BBPS-PriSeg performs inference without manual or automatically generated bounding-box prompts. We constructed a colonoscopy image dataset containing 2240 images, each paired with a Boston Bowel Preparation Scale label and a pixel-wise fecal annotation. Compared with a full-image box baseline based on the Medical Segment Anything Model (MedSAM), BBPS-PriSeg improved the overall Dice similarity coefficient from 91.46% to 92.56% and the positive-sample Dice similarity coefficient from 89.89% to 90.68%, while maintaining the same false-positive rate of 1.96% on negative samples. These results show that clinically interpretable bowel-preparation knowledge can be converted into segmentation-oriented conditioning information, providing a practical artificial intelligence component for automatic fecal segmentation in colonoscopy image analysis systems.
