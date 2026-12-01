---
title: "Reproducing Qwen3.8-27B NVFP4 decoding on a 32 GB RTX 5090"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-12-01T07:53:16+08:00"
link: "https://discuss.huggingface.co/t/reproducing-qwen3-8-27b-nvfp4-decoding-on-a-32-gb-rtx-5090/192902"
tags: ["Qwen3.8-27B", "NVFP4", "投机解码"]
---

# Reproducing Qwen3.8-27B NVFP4 decoding on a 32 GB RTX 5090

开发者用 SGLang 插件在单张 32GB RTX 5090 上复现 Qwen3.8-27B NVFP4 投机解码，报告吞吐提升数据。

[阅读原文](https://discuss.huggingface.co/t/reproducing-qwen3-8-27b-nvfp4-decoding-on-a-32-gb-rtx-5090/192902)

## 内容

I’ve been building AX Engine, an open-source SGLang add-on for speculative decoding. Here’s one setup other people can reproduce: `RadixArk/Qwen3.8-27B-NVFP4` as the target and `incoai/Qwen3.8-27B-DFlash2` as the drafter, on a single 32 GB RTX 5090.

The add-on uses the regular SGLang HTTP API. Its DFlash2 path verifies multiple draft branches in a target-model pass, then commits the accepted path. On an eligible small batch on the 5090, it can verify one tree per request in a shared target pass. That matters because the shape that runs well for one request can behave very differently once there are two.

In the 128-output-token retest, the AX tree delivered 458.8 / 372.1 / 221.2 tok/s for one code / math / chat request. Stock SGLang DFlash2 delivered 352.4 / 287.2 / 172.8 on the same setup. At two requests, aggregate figures were 646.0 / 655.0 / 356.4 versus 473.9 / 475.8 / 284.0. The tree server peaked at 28.9 GB. The report includes the stock vLLM comparison and repeats.

The [repository and quick start](https://github.com/defai-digital/ax-engine-sglang) show the launch command. The [RTX 5090 report](https://github.com/defai-digital/ax-engine-sglang/blob/main/results/sm120_batched_trees/REPORT.md#rtx-5090) has the configuration and measurements. If you try the same target-and-drafter pair, I’d love to see results from longer outputs or a prompt mix you actually serve, including runs where the tree gives you little benefit.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/reproducing-qwen3-8-27b-nvfp4-decoding-on-a-32-gb-rtx-5090/192902)
