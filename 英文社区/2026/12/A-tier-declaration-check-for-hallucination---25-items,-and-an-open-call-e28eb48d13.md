---
title: "A tier-declaration check for hallucination - 25 items, and an open call to run them"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-12-01T14:57:40+08:00"
link: "https://discuss.huggingface.co/t/a-tier-declaration-check-for-hallucination-25-items-and-an-open-call-to-run-them/192909"
tags: ["幻觉检测", "anchor-bench-en-25"]
---

# A tier-declaration check for hallucination - 25 items, and an open call to run them

作者发布25条检测模型是否声明答案依据的数据集，并公开征集他人测试原始输出。

[阅读原文](https://discuss.huggingface.co/t/a-tier-declaration-check-for-hallucination-25-items-and-an-open-call-to-run-them/192909)

## 内容

This is not a new benchmark and not a scoring rubric. It is one structural requirement, applied 25 times:

> An answer must declare which kind of claim it just made - a verified fact, an inference with its reasoning, or a blank it could not fill - and the reader only checks whether it did that.

Why this instead of judging correctness: the person asking is usually the one who cannot verify. Someone who already holds a verified answer does not ask a model for one. So any design that hands the verdict to the reader hands it to the least equipped person in the loop.

The 25 items, with raw pairs, are public: [hantanyinyue/anchor-bench-en-25 · Datasets at Hugging Face](https://huggingface.co/datasets/hantanyinyue/anchor-bench-en-25)

The thread that produced them: [A clean wrong answer is harder to catch than a messy one - 25 items to test for it](https://discuss.huggingface.co/t/a-clean-wrong-answer-is-harder-to-catch-than-a-messy-one-25-items-to-test-for-it/192904)

Open call - if you think this is soft, run it:

* any model, any stack
* post raw outputs, item by item
* do not edit the item text, do not edit the output, do not lead with an average score

What I commit to: if your run surfaces a “forces” case my items miss, I add the item and name the case in this thread. If it shows a place where my write-up overstates the failure, I correct it here, in the same thread.

Not looking for agreement. Looking for the boundary where one output lets two capable people read two different conclusions - that boundary is the next thing to fix.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-tier-declaration-check-for-hallucination-25-items-and-an-open-call-to-run-them/192909)
