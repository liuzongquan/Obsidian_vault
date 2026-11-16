---
title: "Diffusers #15305 — tested the fix in PR #15307: exact"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-11-17T07:16:07+08:00"
link: "https://discuss.huggingface.co/t/diffusers-15305-tested-the-fix-in-pr-15307-exact/191952"
tags: ["diffusers", "LoRA转换", "PR #15307"]
---

# Diffusers #15305 — tested the fix in PR #15307: exact

用户复现并验证diffusers PR #15307对LoRA转换末层重映射的修复，转换后差异由39.05降为0。

[阅读原文](https://discuss.huggingface.co/t/diffusers-15305-tested-the-fix-in-pr-15307-exact/191952)

## 内容

Hello — a short test report on the LoRA converter fix, shared here because we can’t comment on GitHub at the moment.

MaiAditya’s pull request #15307 swaps only lora\_B in the final-layer remaps. We ran the issue’s own reproduction against its head today (torch 2.15.0, CPU):

* Stock diffusers 0.43.0: the converted delta does not match — max difference 39.0527, the reporter’s value.
* PR #15307, at its current head: the converted delta matches exactly — max difference 0.0 — and the converted lora\_A equals the original.

Thank you to MaiAditya for the report and the fix. From our side, it does exactly what it should.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/diffusers-15305-tested-the-fix-in-pr-15307-exact/191952)
