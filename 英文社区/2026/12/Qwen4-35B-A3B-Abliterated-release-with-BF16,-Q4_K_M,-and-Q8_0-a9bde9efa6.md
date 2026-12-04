---
title: "Qwen4-35B-A3B Abliterated release with BF16, Q4_K_M, and Q8_0"
source: "Hugging Face Forums"
category: "英文社区"
score: 70
published: "2026-12-04T18:39:16+08:00"
link: "https://discuss.huggingface.co/t/qwen4-35b-a3b-abliterated-release-with-bf16-q4-k-m-and-q8-0/193098"
tags: ["Qwen4-35B-A3B", "Abliterated", "GGUF量化"]
---

# Qwen4-35B-A3B Abliterated release with BF16, Q4_K_M, and Q8_0

社区发布 Qwen4-35B-A3B 去拒答权重及 Q4_K_M、Q8_0 GGUF 版本，并给出 GSM8K、MMLU 等抽样评测对比。

[阅读原文](https://discuss.huggingface.co/t/qwen4-35b-a3b-abliterated-release-with-bf16-q4-k-m-and-q8-0/193098)

## 内容

I released standalone Qwen4-35B-A3B Abliterated weights and two GGUF builds under Apache 2.0. The BF16 release is 113.65 GB. The llama.cpp builds are 36.08 GB for Q4\_K\_M and 59.98 GB for Q8\_0. Both quantizations passed load and generation smoke tests.

I evaluated stock Qwen4 and the release on the same prompts. The table shows the sampled capability runs.

| Task | Stock BF16 | Release BF16 | Release Q4\_K\_M |
| --- | --- | --- | --- |
| GSM8K | 13/16 | 14/16 | 13/16 |
| IFEval | 8/16 | 9/16 | 8/16 |
| MMLU | 87/114 | 86/114 | 85/114 |
| MMLU-Pro | 20/28 | 19/28 | 21/28 |

On 100 matched benign JailbreakBench prompts, the automated grader counted 34 full or partial refusals for stock BF16, 4 for release BF16, and 5 for Q4\_K\_M. These counts describe the first 128 generated tokens.

[BF16 release and evaluation setup](https://huggingface.co/w3joe/Qwen4-35B-A3B-abliterated) · [GGUF downloads and checksums](https://huggingface.co/w3joe/Qwen4-35B-A3B-abliterated-GGUF)

I’d welcome reports on local memory use and real-world structured output, particularly how Q4\_K\_M compares with Q8\_0 on the same prompts and runtime.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/qwen4-35b-a3b-abliterated-release-with-bf16-q4-k-m-and-q8-0/193098)
