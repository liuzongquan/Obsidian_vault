---
title: "spectroxide: A code package for computing cosmic microwave background spectral distortions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24838"
tags: ["spectroxide", "Claude Code", "AI辅助科研"]
---

# spectroxide: A code package for computing cosmic microwave background spectral distortions

由Claude Code在物理学家监督下写出约1.2万行Rust的宇宙微波背景谱畸变计算包并做验证。

[阅读原文](https://arxiv.org/abs/2604.24838)

## 内容

arXiv:2604.24838v2 Announce Type: replace-cross
Abstract: We present spectroxide, a code package for computing cosmic microwave background spectral distortions in which all ${\sim}12{,}000$ lines of Rust code, Python interface, and over 950 automated tests were written by an AI assistant (Claude Code) under human physicist supervision. The solver evolves the photon Boltzmann equation under Compton scattering, double Compton emission, and Bremsstrahlung from $z \sim 5 \times 10^6$ to the present, computing spectral distortions from arbitrary heat and photon injection within this redshift range. No fully open-source code of this kind is publicly available; we validate against analytic limits, published spectra, and publicly available precomputed Green's function tables. We document the development as a case study in AI-assisted scientific computing, highlighting how domain expertise caught physics bugs (incorrect dimensional prefactors, near-cancellation errors) that evaded the full automated test suite, and document the practices and validation methodology we found effective for human--AI collaborative development of scientific software. We make spectroxide publicly available on GitHub.
