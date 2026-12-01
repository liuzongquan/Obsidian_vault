---
title: "Blind Denoiser Selection Without Noise Identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40056"
tags: ["盲去噪选择", "最近邻路由", "无需噪声识别"]
---

# Blind Denoiser Selection Without Noise Identification

提出按最佳去噪器标注校准图像并做最近邻路由，无需识别噪声即可选择去噪器。

[阅读原文](https://arxiv.org/abs/2611.40056)

## 内容

arXiv:2611.40056v1 Announce Type: new
Abstract: Denoisers are increasingly specialized, each strong on the noise it was designed or trained for and weak elsewhere. When many images of unknown origin must be denoised without clean references, as in an automated pipeline, inspecting the output of every candidate is impractical, and the usual choice is to apply the denoiser that performs best on average, which in the pools we study falls 1 to 2.5 dB short of the best choice for each image. Existing methods close this gap by identifying the corruption first or by running every candidate and scoring the outputs. We show that choosing a denoiser does not require identifying the corruption, because corruptions that differ often call for the same denoiser. We label a set of calibration images by the candidate that denoises each one best rather than by its corruption, describe every image by thirteen statistics of its noise, and send a new image to the denoiser of its nearest calibration image. In this space, an image's nearest neighbor has the same best denoiser in 83 to 89% of cases but the same corruption in only 60%. On corruptions withheld from calibration, routing recovers 43 to 66% of the improvement available from a perfect per-image choice, with one denoising call and no retraining, and it outperforms seven selectors that run and score every candidate. Learned routers trained on the same labels do no better, so a simple designed descriptor is sufficient once the calibration images are labeled by their best denoiser. On real camera noise, which lies far from every calibration image, the descriptor flags most images before any denoiser is run, and adding labeled references removes most of the loss without retraining. For JPEG compression, adding references together with one new denoiser brings routing within 0.25 dB of a perfect per-image choice.
