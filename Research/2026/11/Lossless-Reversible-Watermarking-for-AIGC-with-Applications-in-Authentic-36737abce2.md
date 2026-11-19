---
title: "Lossless Reversible Watermarking for AIGC with Applications in Authentication"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23395"
tags: ["可逆水印", "AIGC认证", "无损恢复"]
---

# Lossless Reversible Watermarking for AIGC with Applications in Authentication

提出面向AIGC的无损可逆水印框架，利用低熵生成信息和鲁棒潜空间水印实现失真后原图精确恢复，并支持密码学认证。

[阅读原文](https://arxiv.org/abs/2611.23395)

## 内容

arXiv:2611.23395v1 Announce Type: cross
Abstract: AIGC watermarking is commonly used for tracing, but it can also support applications such as authentication and tampering detection. We study lossless reversible watermarking, which enables exact recovery of the original watermarked image after permissible distortions. By exploiting the relatively low entropy of the information required for image generation, together with robust latent-space watermarking, we design a framework that preserves sufficient information for lossless recovery. We then apply the framework to AIGC authentication, which generally faces two key challenges. First, the authentication mechanism must resist adaptive adversaries. Second, the content relevant to authentication, such as visual designs or expressed messages, may depend on application requirements that are not known at generation time. To solve these difficulties, we incorporate cryptographic message authentication to provide unforgeability against adaptive attacks. Lossless recovery provides the original image as reference evidence, after which a suitable analyzer can be selected to make the authentication decision. Experiments on Stable Diffusion demonstrate exact recovery under a wide range of distortions.
