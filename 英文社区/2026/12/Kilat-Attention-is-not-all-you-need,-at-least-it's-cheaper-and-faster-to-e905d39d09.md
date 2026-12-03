---
title: "Kilat Attention is not all you need, at least it's cheaper and faster to train"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-12-03T07:50:04+08:00"
link: "https://discuss.huggingface.co/t/kilat-attention-is-not-all-you-need-at-least-its-cheaper-and-faster-to-train/193032"
tags: ["Kilat v2.0", "MFU 2.25x", "显存降低 3.3x"]
---

# Kilat Attention is not all you need, at least it's cheaper and faster to train

Kilat v2.0 称相比 HF LLaMA-3 提升 2.25 倍 MFU、显存降低 3.3 倍，并开放权重。

[阅读原文](https://discuss.huggingface.co/t/kilat-attention-is-not-all-you-need-at-least-its-cheaper-and-faster-to-train/193032)

## 内容

[![kilat_vs_hf_blackwell_suite3](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/8/18c2ff3317abce2b363e76d06e48d5887f08ce6c_2_690x241.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/8/18c2ff3317abce2b363e76d06e48d5887f08ce6c.jpeg "kilat_vs_hf_blackwell_suite3")

Can we make small LLM & MoE architectures significantly faster and lighter on VRAM without sacrificing throughput?

We built **Kilat v2.0** (using Macro-Synergy + Chunked CE) and benchmarked it head-to-head against HF LLaMA-3, Qwen2, Mistral, GPT-2, and Mixtral (`N=2048, B=16, BF16` on Blackwell):

![:white_check_mark:](https://emoji.discourse-cdn.com/apple/white_check_mark.png?v=16 ":white_check_mark:") **2.25× higher MFU** & **3.3× lower VRAM** vs. HF LLaMA-3 (Dense 114M) ![:white_check_mark:](https://emoji.discourse-cdn.com/apple/white_check_mark.png?v=16 ":white_check_mark:") **2.85× higher MFU** & **3.0× lower VRAM** vs. HF Mixtral (MoE 151.5M) ![:white_check_mark:](https://emoji.discourse-cdn.com/apple/white_check_mark.png?v=16 ":white_check_mark:") **~291k tok/s** peak throughput with flat memory scaling up to 4K context

[![kilat_vs_hf_blackwell_suite1](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/0/0/0056fffce1e423228497b434cb3aafbba348b250_2_690x240.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/0/0056fffce1e423228497b434cb3aafbba348b250.png "kilat_vs_hf_blackwell_suite1")

The weights are open and ready for testing! Try them out, stress-test them on your hardware, and let us know what you think:

![:small_blue_diamond:](https://emoji.discourse-cdn.com/apple/small_blue_diamond.png?v=16 ":small_blue_diamond:") **Kilat-Small-150M (Base):** [AiRukua/kilat-small-150M · Hugging Face](https://huggingface.co/AiRukua/kilat-small-150M)

![:small_blue_diamond:](https://emoji.discourse-cdn.com/apple/small_blue_diamond.png?v=16 ":small_blue_diamond:") **GitHub Repo:** [GitHub - Airukua/Kilat: Lightweight transformer toolkit, hybrid attention (global decay + latent MLA), MoE FFN, KV-cache inference, and production training loop. Built for LLM research. · GitHub](https://github.com/Airukua/Kilat)

![:handshake:](https://emoji.discourse-cdn.com/apple/handshake.png?v=16 ":handshake:") **Open for Collaboration:** This is still an ongoing research project, and I am very open to collaborating! All benchmark scripts are available in the GitHub repo so anyone can reproduce and validate these results independently. Feel free to fork it, test it, share it, or open an issue/PR!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/kilat-attention-is-not-all-you-need-at-least-its-cheaper-and-faster-to-train/193032)
