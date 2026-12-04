---
title: "FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.06169"
tags: ["FastLVU", "长视频问答", "参数化记忆"]
---

# FastLVU: Fast Long-Video Understanding via Parametric Memory Retrieval

提出FastLVU用循环超网络构建可复用参数化记忆做帧选择，Qwen3-VL-4B下LVBench达56.9%，单A800上每查询耗时从100.5秒降至9.8秒。

[阅读原文](https://arxiv.org/abs/2612.06169)

## 内容

arXiv:2612.06169v1 Announce Type: new
Abstract: Long-video question answering requires locating sparse visual evidence, but repeatedly processing long visual contexts is costly. We present FastLVU, a framework for efficient frame selection through reusable parametric memory. A recurrent hypernetwork constructs query-independent local and global memories with linear-complexity state updates. These memories are built without per-video gradient optimization and reused across questions. For each question, a parameter decoder generates chunk-specific LoRA updates, enabling a frozen vision-language backbone to rank video segments by question likelihood with text-only inputs. The frozen base model then answers from 64 retrieved original frames, retaining access to fine-grained visual evidence. We evaluate FastLVU across three backbones and four benchmarks. With Qwen3-VL-4B, it achieves state-of-the-art QA accuracy among the compared frame-selection methods on all four benchmarks, including 56.9% on LVBench. On a single A800 with 76 questions from five LVBench videos, FastLVU reduces amortized per-query time from 100.5 to 9.8 seconds, a 10.3x speedup, and peak GPU memory from 64.9 to 13.4 GiB relative to full-context recomputation. The same memories also support video-level filtering for question answering over a video library.
