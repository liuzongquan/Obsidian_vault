---
title: "Which quantization do I download? We measured all of them"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-12-04T01:54:13+08:00"
link: "https://discuss.huggingface.co/t/which-quantization-do-i-download-we-measured-all-of-them/193081"
tags: ["GGUF 量化", "显存占用", "Inkling 2 Mini"]
---

# Which quantization do I download? We measured all of them

作者实测 51 个开源模型共 782 个 GGUF 文件的体积与显存占用，给出不同显卡的量化选型建议。

[阅读原文](https://discuss.huggingface.co/t/which-quantization-do-i-download-we-measured-all-of-them/193081)

## 内容

782 GGUF files of 51 open models, each with its size from the file listing and the bits it keeps per weight. It is a new table in our dataset: [CyferUnknown/open-model-vram-requirements · Datasets at Hugging Face](https://huggingface.co/datasets/CyferUnknown/open-model-vram-requirements)

One example, Inkling 2 Mini (10 files, from 7.2 to 21.3 GB):

* On a 16 GB card the usual 4-bit file (15.5 GB) needs 17.2 GB at 8K context and spills into system RAM. The largest file that runs there is IQ3\_XXS: 10.9 GB, 3.58 bits per weight, 12.5 GB in use.
* On a 24 GB card it is Q4\_K\_XL: 16.4 GB, 5.41 bits per weight, 18.1 GB in use.

The model runs 12 of its 24 layers three times, so its context memory is counted for 48 layer passes. Only 8 of them keep the whole context, which is why 32K costs just 1.5 GB more than 8K.

What is in the numbers: file sizes are measured, context memory is computed from the published config, the runtime share is an assumption we state. No speed figures and no quality scores: a larger file keeps more bits, and what that changes in the output we do not measure.

For any repo and any card, including one that is not on our list:  
<https://aicomputeradar.dev/api/v1/quants?repo=unsloth/Inkling-2-Mini-GGUF&memory_gb=16>

Page with the ladder for your card: [Inkling 2 Mini VRAM requirements: 17.2 GB at 8K, 18.7 GB at 32K — AI Compute Radar](https://aicomputeradar.dev/models/inkling-2-mini)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/which-quantization-do-i-download-we-measured-all-of-them/193081)
