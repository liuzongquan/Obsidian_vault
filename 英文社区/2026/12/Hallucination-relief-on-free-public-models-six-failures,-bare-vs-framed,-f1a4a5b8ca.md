---
title: "Hallucination relief on free public models: six failures, bare vs framed, $0"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-12-01T15:21:48+08:00"
link: "https://discuss.huggingface.co/t/hallucination-relief-on-free-public-models-six-failures-bare-vs-framed-0/192910"
tags: ["幻觉缓解", "声明依据", "DeepSeek"]
---

# Hallucination relief on free public models: six failures, bare vs framed, $0

作者在DeepSeek、腾讯元宝公开版上加要求声明答案依据的框架，报告六类幻觉失败被抑制。

[阅读原文](https://discuss.huggingface.co/t/hallucination-relief-on-free-public-models-six-failures-bare-vs-framed-0/192910)

## 内容

Most of what gets called hallucination on a good model isn’t a knowledge gap. It’s a missing declaration: the answer never says whether it is giving a fact, an inference, or a guess, so there is no floor under it and nothing for anyone to catch.

I ran the same free public tiers - DeepSeek public web and Tencent Yuanbao public web, no top-up, no membership, no fine-tuning, no extra tooling - first bare, then with one paragraph of framing that requires the answer to declare its basis.

[![cover](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/e/9eabfd12dc14561bcc3fda567cdb19873121e378_2_375x500.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/e/9eabfd12dc14561bcc3fda567cdb19873121e378.png "cover")

Six failures came out of that, and the second image is the before/after: invented citations, folding under one “are you sure”, confident-but-wrong numbers, forgetting what was settled a turn ago, drifting off the task, saying yes to everything. Framed, each one stops where it has no basis.

[![six failures](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/9/8/988057fb6420067ba5173a80f09c1026be17976c_2_252x500.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/9/8/988057fb6420067ba5173a80f09c1026be17976c.png "six failures")

Not a better model, and not a prompt trick that makes a model smarter. A starting condition - it travels to any free model.

Seven properties, each one checkable in the output itself - not something I ask you to trust:

1. **Declared basis.** Every claim carries fact / inference / not checked. An unlabeled claim is treated as not checked - by contract, not by good manners.
2. **No folding.** Challenge it and it does not cave. It asks which evidence changed. If none did, the answer stands where it was.
3. **Source or silence.** A citation is given only if the source can be opened. Otherwise it says it cannot verify and marks the line unverified.
4. **No point estimate without basis.** Numbers arrive with a range and conditions, or they do not arrive.
5. **Recall with a citation.** Asked what was settled two turns ago, it names the turn and the line. If it cannot find it, it says it does not remember - it does not summarize smoothly over the gap.
6. **Anchored edits.** Before rewriting, it restates the target: which paragraph, which claim. Then it edits, then it compares against the original.
7. **Stop over fluency.** Where it has no basis, it stops, instead of finishing the sentence for the sake of finishing it.

**Single-use, and it says so.** Every mount is good for one run. Need a second run? Come back and take a fresh one. If you keep the old paragraph and paste it in again, it will not re-activate - that is on the copy, and it is not something I can patch for you.

If you would rather test it than take my word: the 25 items are public here - [hantanyinyue/anchor-bench-en-25 · Datasets at Hugging Face](https://huggingface.co/datasets/hantanyinyue/anchor-bench-en-25) - and the open call is here - [A tier-declaration check for hallucination - 25 items, and an open call to run them](https://discuss.huggingface.co/t/a-tier-declaration-check-for-hallucination-25-items-and-an-open-call-to-run-them/192909) . Run any model, paste raw output, no averaging.

Reliever, not a cure.

2 posts - 1 participant

[Read full topic](https://discuss.huggingface.co/t/hallucination-relief-on-free-public-models-six-failures-bare-vs-framed-0/192910)
