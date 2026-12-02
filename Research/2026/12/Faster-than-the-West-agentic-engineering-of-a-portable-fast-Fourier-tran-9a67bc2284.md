---
title: "Faster than the West: agentic engineering of a portable fast Fourier transform"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00427"
tags: ["FFT", "编码Agent", "Julia"]
---

# Faster than the West: agentic engineering of a portable fast Fourier transform

记录编码Agent在专家指导下7天构建便携FFT库，多数场景快于现有库。

[阅读原文](https://arxiv.org/abs/2612.00427)

## 内容

arXiv:2612.00427v1 Announce Type: cross
Abstract: Coding agents increasingly write scientific software. We asked whether one, guided by a domain expert, can match the best hand-engineered libraries, and what the expert contributes. The fast Fourier transform is a severe test: its reference, FFTW, embodies decades of expert work. Here an agent built such a library in 60 active hours within 7 days up to its public release. One Julia package runs on ARM and x86 processors, Apple and NVIDIA graphics processors and as a C library. Measured 9 days later, it was faster than the fastest other library in 76-85% of cases on the processors and in 73% on the Apple graphics processor, and on a par with VkFFT on the NVIDIA graphics processor. The record shows the agent taking up gaps measured against competitors while the expert mostly checked its work; a few decisions on what to measure against acted as the specification.
