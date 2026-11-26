---
title: "Blind spatially varying PSF estimation for fluorescence microscopy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34607"
tags: ["DeepBlur", "PSF估计", "荧光显微"]
---

# Blind spatially varying PSF estimation for fluorescence microscopy

提出DeepBlur从单张生物结构图盲估计空间变化PSF，并改善去卷积。

[阅读原文](https://arxiv.org/abs/2611.34607)

## 内容

arXiv:2611.34607v1 Announce Type: cross
Abstract: Optical aberrations degrade fluorescence microscopy images and measuring the underlying point spread function (PSF) often requires dedicated acquisitions or isolated emitters. Here we introduce DeepBlur, a neural network that estimates spatially varying two-dimensional PSFs directly from single images of biological structures. Trained entirely on physical simulations spanning aberrations, illumination and noise, it adapts to diverse imaging conditions without requiring user-supplied optical parameters. Using a deformable mirror, we acquire 1,290 images and assess blind PSF estimates against independent references. DeepBlur estimates agree closely with these references and improve deconvolution of experimentally aberrated images. Local PSF estimation also enables correction of spatially varying defocus and improves random-illumination super-resolution reconstruction in biological tissue. Available through DeepInv, a napari plugin and a web demonstration, DeepBlur can be readily integrated into computational microscopy workflows.
