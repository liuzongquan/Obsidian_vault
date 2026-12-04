---
title: "Undertone: Personalizing Frozen VLM Aesthetic Judges from Few Ratings"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27110"
tags: ["Undertone-P", "审美个性化", "PARA基准"]
---

# Undertone: Personalizing Frozen VLM Aesthetic Judges from Few Ratings

Undertone-P用冻结VLM判官加高斯先验，仅需少量评分即可个性化图像审美判断，PARA上Spearman达0.640。

[阅读原文](https://arxiv.org/abs/2609.27110)

## 内容

arXiv:2609.27110v3 Announce Type: replace-cross
Abstract: Image quality and aesthetics models predict the average rating of many people, but tastes differ, so a personalized model must learn each new user's taste from the few images they rate. Fitting a model to one person from scratch fails with ten ratings, and networks fine-tuned per person carry over poorly to new kinds of images. We present Undertone-P, which trains no network. Frozen vision-language model (VLM) judges describe each image by the probability they give each rating and by their internal state. From many other raters, Undertone-P learns a Gaussian prior over how a person's taste departs from the crowd's; a new user's few ratings then only choose among these known departures, in one closed-form update. On Ryu and Yanaka's PARA benchmark, the prior alone ranks a person's unseen photographs with a Spearman correlation of .640, above the best published results with 10 and 100 ratings (.581 and .620); 10 and 100 of the person's own ratings raise it to .648 and .676. These ratings help most where tastes depart from the crowd: with 100 ratings, +.067 for the raters who agree least with it and +.206 on LAPIS artworks, against +.037 overall. Without any ratings, the judges predict PARA's average scores at .835, above every published model we ran. Networks trained on PARA still lead under PARA's original protocol.
