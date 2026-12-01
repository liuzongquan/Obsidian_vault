---
title: "SpaceTeknopoliVision v3 (\"Reka Nišava\"): Zero-Dependency C++20 SIMD + PyTorch Edge CV Ecosystem (Models, Dataset, Gradio Space & DOI)"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-12-01T15:55:33+08:00"
link: "https://discuss.huggingface.co/t/spaceteknopolivision-v3-reka-nisava-zero-dependency-c-20-simd-pytorch-edge-cv-ecosystem-models-dataset-gradio-space-doi/192916"
tags: ["STVNet", "边缘CV", "树莓派5"]
---

# SpaceTeknopoliVision v3 ("Reka Nišava"): Zero-Dependency C++20 SIMD + PyTorch Edge CV Ecosystem (Models, Dataset, Gradio Space & DOI)

作者开源零依赖 C++20 SIMD 与 PyTorch 边缘视觉生态，含模型、数据集与树莓派实机基准。

[阅读原文](https://discuss.huggingface.co/t/spaceteknopolivision-v3-reka-nisava-zero-dependency-c-20-simd-pytorch-edge-cv-ecosystem-models-dataset-gradio-space-doi/192916)

## 内容

Hi Hugging Face community!

I am excited to share **SpaceTeknopoliVision v3 (“Reka Nišava”)**, an end-to-end computer vision ecosystem written from scratch in **C++20** and **PyTorch** with zero external classic computer vision library dependencies, engineered for occluded agricultural canopies and resource-constrained Edge AI hardware.

### Core Technical Highlights

* **FusedISP:** Single-pass ARM NEON and x86 AVX2 SIMD preprocessing kernel (`~0.46 ms` for `1080p → 640p`) paired with a `64-byte` aligned `O(1)` `ArenaPool`, zero-copy `DLPack` tensor sharing, and a cross-platform **Dual-Layer Memory Gatekeeper** (macOS, Linux, Windows).
* **STV-CV:** `42` deterministic native C++20 operators across six canonical domains.
* **STV-Net v3 (“Reka Nišava”):** Algebraic `RepConv` folding (`1.53M → 1.13M` deploy parameters), lossless `2×2` Space-to-Depth `P2→P3` injection (`SPDConvP2ToP3`), P5-pruned `STVBiFPNLite`, NMS-free `DualAssignHead` (`o2m` pruned at export), and `CWD + Logit/DFL` knowledge distillation.
* **`.stvm` Binary Container:** `128-byte` header zero-copy `mmap` format with optional `AES-256-GCM` weight encryption.

### Verified Benchmarks (100 Unseen Dense Test Frames · 4,010 GT · `seed=42`)

* **STVNet-Nano v3 (KD):** `2.18 MB` (`.stvm` FP16) / `1.38 MB` (`ONNX INT8`) · `0.6374` Test mAP@50 (retaining 100.0% of teacher `STVNet-Small v3`) · `0.5282` F1 (`conf=0.25`) · **`61.4%` dense canopy recall** (`≥15 GT/image`) · **`55.1%` small-object recall** (`<32×32 px`) · **`0 / 100` zero-detection failures**.
* **Physical Raspberry Pi 5 CPU Verification:** On-device CPU training completed (`20` epochs in `2.35 hours` under `0.86 GB` peak RAM), achieving `23.89 FPS` ONNX and `11.81 FPS` live `.stvm` video inference (`54.54 FPS` @ `17.62 W` on NVIDIA RTX A5000).

### Official Links

* **Hugging Face Collection (18 Models + FirstDataset v3 + Live Gradio Space):** [SpaceTeknopoliVision - a denizzhansahin Collection](https://huggingface.co/collections/denizzhansahin/spaceteknopolivision-6b0d317569a986c8d1e3f600)
* **Archival Paper (Zenodo DOI `10.5281/zenodo.24698675`):** [SpaceTeknopoliVision v3 ("Reka Nišava"): A Sovereign C++20 and PyTorch Computer Vision Ecosystem Combining Hybrid CNN-Transformer Evolution, Single-Pass SIMD Preprocessing, and Multi-Platform Edge Verification | Zenodo](https://doi.org/10.5281/zenodo.24698675)

*(Direct links to the Live Gradio Demo, GitHub C++20/PyTorch repository, and interactive documentation portal are in the first reply below.)*

Would love to hear your technical feedback on the C++20 SIMD preprocessing pipeline, knowledge distillation for dense small objects, or physical Raspberry Pi 5 edge deployment!

[![fig4_dense_canopy_zero_det](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/3/a/3a13ba9ae4eefef32692d9097608af5a097aa553_2_690x220.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/3/a/3a13ba9ae4eefef32692d9097608af5a097aa553.png "fig4_dense_canopy_zero_det")

[![fig7_pi5_real_hardware](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/3/8/381ca9b4c71780a0ca47fd03082f1cdb546e1d48_2_690x226.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/3/8/381ca9b4c71780a0ca47fd03082f1cdb546e1d48.png "fig7_pi5_real_hardware")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/spaceteknopolivision-v3-reka-nisava-zero-dependency-c-20-simd-pytorch-edge-cv-ecosystem-models-dataset-gradio-space-doi/192916)
