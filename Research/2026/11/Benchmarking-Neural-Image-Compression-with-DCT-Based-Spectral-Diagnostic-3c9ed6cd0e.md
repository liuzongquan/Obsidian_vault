---
title: "Benchmarking Neural Image Compression with DCT-Based Spectral Diagnostics"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10000"
tags: ["神经图像压缩", "DCT", "频谱诊断"]
---

# Benchmarking Neural Image Compression with DCT-Based Spectral Diagnostics

提出基于DCT基的基准，测量神经图像压缩的频谱泄漏与目标频率增益，揭示标量指标未反映的行为。

[阅读原文](https://arxiv.org/abs/2611.10000)

## 内容

arXiv:2611.10000v1 Announce Type: cross
Abstract: Neural image compression (NIC) models are commonly evaluated with scalar rate-distortion metrics, which do not show how a codec treats individual spatial frequencies. We propose a benchmark that probes codecs with the DCT basis matrix and single-frequency test images. We measure relative off-target energy (leakage), the fraction of reconstruction energy outside the probed frequency, together with target-frequency gain. Exact decompositions and bounds relate these measurements to reconstruction error. At operating points nearest 1 bpp, the BMSHJ, MBT, and Cheng2020 models leave 80-97% of their reconstructed high-band energy outside the target bin and have target-frequency gains of 0.02-0.23, whereas TCM and FTIC attain off-target energy in the classical-codec range. Both probe types identify behavior absent from scalar metrics: released Cheng2020-Anchor models produce extreme pre-clamp outputs on isolated single-frequency inputs. Finally, decoder-only fine-tuning with natural-image and leakage losses reduces basis off-target energy by 90-99.8% across all eight evaluated architectures while keeping the bitstream fixed, at a Kodak PSNR cost of 0.09-0.59 dB.
