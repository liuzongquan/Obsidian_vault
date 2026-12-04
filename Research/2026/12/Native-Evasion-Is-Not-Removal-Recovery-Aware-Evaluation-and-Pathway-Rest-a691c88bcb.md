---
title: "Native Evasion Is Not Removal: Recovery-Aware Evaluation and Pathway-Restricted Regeneration for Latent Watermarks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05397"
tags: ["潜空间水印", "PRR", "水印移除"]
---

# Native Evasion Is Not Removal: Recovery-Aware Evaluation and Pathway-Restricted Regeneration for Latent Watermarks

提出恢复感知评估与路径受限再生PRR，区分水印规避与真正移除，提升内容保真。

[阅读原文](https://arxiv.org/abs/2612.05397)

## 内容

arXiv:2612.05397v1 Announce Type: new
Abstract: Diffusion models can hide a watermark in the random noise from which an image is generated. Attacks that try to remove it are usually judged by one question: does the provider's standard detector still find it? We show that this overstates removal. A verifier can re-run its test in a few cheap ways: invert the image with another number of steps, test the sign-flipped noise, recompress the image, or, in a reference-assisted setting that still holds the original image, align the two first. On 128 Stable Diffusion XL images, these tests find the watermark again in 41 of the 127 images that Imprint appeared to clean, using the attacked image alone, and alignment finds it in 106 of the 128 images cleaned by the Next Frame Prediction Attack (NFPA). To see what lets an attack evade these tests, we trace each route by which information from the original reaches the attacked image, and limit how much each route can carry. If the noisy starting image keeps almost nothing, the image-only tests miss the watermark in 99.8\% of outputs, but the subject survives in only 7.6\%. Our pathway-restricted regeneration (PRR) therefore splits the two jobs: it starts from fresh noise, which carries no watermark, and passes content only through DINOv2 features, which describe what the image shows. A data-processing bound limits what an image-only verifier can find to what those features carry. At detection thresholds set on clean images, PRR keeps the main subject and passes every test on 98.6\% of 1,024 outputs across four Gaussian Shading and Tree-Ring settings, more than every compared attack.
