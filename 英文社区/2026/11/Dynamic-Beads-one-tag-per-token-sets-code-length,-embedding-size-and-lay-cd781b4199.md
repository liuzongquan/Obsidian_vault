---
title: "Dynamic Beads: one tag per token sets code length, embedding size and layer depth. 1.4x faster prompt reading on Qwen3.8-27B"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-29T13:07:43+08:00"
link: "https://discuss.huggingface.co/t/dynamic-beads-one-tag-per-token-sets-code-length-embedding-size-and-layer-depth-1-4x-faster-prompt-reading-on-qwen3-8-27b/192802"
tags: ["Dynamic Beads", "token分层", "Qwen3-27B"]
---

# Dynamic Beads: one tag per token sets code length, embedding size and layer depth. 1.4x faster prompt reading on Qwen3.8-27B

作者提出Dynamic Beads，按词频分层设置token编码长度、嵌入维度与层深，在Qwen3-27B上提示读取快1.4倍。

[阅读原文](https://discuss.huggingface.co/t/dynamic-beads-one-tag-per-token-sets-code-length-embedding-size-and-layer-depth-1-4x-faster-prompt-reading-on-qwen3-8-27b/192802)

## 内容

Hi all. I love AI, and I keep asking one question: why does a language model spend the same work on the word “the” as on a rare technical term?

Today every token gets the same size of ID, the same size of embedding, and a trip through every layer. We wrote up a design that changes that, called **Dynamic Beads**. I am sharing the ideas and what we measured, including one test that went against us, to get honest feedback.

**Full write-up:** [Dynamic Beads: One Tag per Token Sets Code Length, Embedding Size and Layer Depth | Benny Labs Foundation](https://bennylabs.org/dynamic-beads/paper/)

## 1. Tiers, like shelves

We call a token a “bead”. The vocabulary is split into tiers, and each tier is named by how many bits its codes use. Common beads sit in short-code tiers. Rare beads sit in long-code tiers. Each bead’s code is a short tag that names its tier, plus a payload.

[![Tiers: common beads get short codes](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/a/4a86e99ee15946f5d6be09d9f722d7aa3e5dfb4a_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/4/a/4a86e99ee15946f5d6be09d9f722d7aa3e5dfb4a.jpeg "Tiers: common beads get short codes")

## 2. One tag sets three things

The model reads the tier from the tag. That one read sets:

* **Code length:** how many bits the bead takes to send and store.
* **Embedding size:** each tier has its own embedding table. Rare beads get a narrower embedding, mapped up to the model’s width.
* **Layer depth:** a default number of transformer layers for that bead. Past that depth, the bead skips the feed-forward work, while light attention continues so other tokens can still see it.

[![One tag sets code length, embedding size and layer depth](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/2/b/2bb809bcdc2821faa21220896f709cdf68e2db5c_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/2/b/2bb809bcdc2821faa21220896f709cdf68e2db5c.jpeg "One tag sets code length, embedding size and layer depth")

## 3. A depth guard for the words that matter

Frequency is a bad guide for some words. “Not” is very common and very important. So a depth guard raises the depth for negations, numbers, logical operators and pronouns, and for any spot where the model’s confidence is low.

[![The depth guard sends protected words through every layer](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/8/7/87429ee56e73664ba79bb8ee7ed241298deace9f_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/8/7/87429ee56e73664ba79bb8ee7ed241298deace9f.jpeg "The depth guard sends protected words through every layer")

## 4. Tiers that move, like a sports league

Usage is counted. A bead that gets used more is promoted to a shorter tier, and the least-used bead there is relegated. A newcomer has to beat it by a set margin for a set time, so beads do not bounce back and forth. Each tier updates at its own pace. Every change ships as one validated version bundle, and each request runs under one bundle from start to finish.

[![Promotion and relegation between tiers](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/d/f/dfed850fae97a2612b9bfdd550b7544e934617c3_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/d/f/dfed850fae97a2612b9bfdd550b7544e934617c3.jpeg "Promotion and relegation between tiers")

## 5. A personal tier

One range of codes is reserved per user. If you type the same long phrase every day, it becomes one personal bead that takes one input position. It is only used after a test shows the model treats the single bead like the full phrase. The shared model weights stay unchanged for everyone.

[![A personal tier over one shared model](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/e/1/e12835063b5324e731c22d299fffc2c8a3e30da8_2_690x462.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/e/1/e12835063b5324e731c22d299fffc2c8a3e30da8.jpeg "A personal tier over one shared model")

## 6. Three more ideas in the same design

* **A ladder up to concepts.** Tiers run from words to phrases, sentences and concepts. Differently worded questions with the same meaning map to one concept bead, and a stored answer can be returned without running the model, but only after checks on names, numbers, negation, dates and permissions.
* **Spoon-fed knowledge.** A new fact is taught to a temporary shadow copy of a few weights, used through a gate, then folded into the main weights and retired.
* **Growth in reserve.** Spare blocks of parameters sit dormant at zero output and are skipped until the model needs them, then switched on only after they pass a held-out test.

## What we measured: small models built from scratch

| Test | Result |
| --- | --- |
| Depth guard on a negation test | 53.7% right without the guard, 99.9% with it, at 55.8% of the layer work |
| Tiers placed by use, against beads placed at random | 55.8% of the layer work, against 83.0% |
| Code length in a toy language of 128 beads | 4.66 bits per bead, against 7.00 fixed (4.52 is the best possible) |
| The margin rule for moving tiers | Tier moves over 12 periods fell from 186 to 12 |
| Client and server dictionaries, one message lost | 899 messages decoded right and 0 wrong with check values |
| Tier depths put onto SmolLM2-135M | Read 1.31 times as fast at 50.5% of the layer work, 100% on the negation test |

## What we measured: Qwen3.8-27B

We then put the tier depths onto an existing open model, with a short tune-up.

| Test | Result |
| --- | --- |
| Reading a long prompt | 1.41 times as fast at 16,384 tokens, 1.47 times at 65,536 |
| Same next token as the original model | 93.5% of the time, at 63.9% of the prompt’s layer work |
| Hidden needles found, and negation questions | 18 of 18, and 60 of 60 |
| GSM8K | 95.0%, against 93.9% for the original |
| Code length on 729,930 held-out tokens | 12.1 bits per token, against 18 fixed (33% shorter) |
| Narrower embeddings for rare tokens | 73.2% of the input embedding table removed, KL 0.009 at full depth before any training |

## What did not hold up

I want to be upfront about this one. On Qwen3.5-9B, a shuffled tag scored the same as the real tag (85.3% against 85.7%), and random depths that kept the guard scored about the same too. In that test the depth guard did the real work, and the tier depths added nothing we could measure beyond it. So the guard is well supported, and “frequency should set depth” is still an open question on mid-size models. The models also stayed weak at adding numbers taken from a long document.

Shorter codes alone do not make a model faster. The speed comes from fewer layers per bead, and the tests above cover reading the prompt, not writing the answer.

## What is not new, and what I would love to hear

Variable-length codes, early exit, adaptive embedding sizes and answer caches all exist. The part we think is new is tying them to one tag on the token itself, and letting tokens move between tiers while the model is in use.

1. Why would a shuffled tag tie the real one? What test would settle whether frequency should set depth?
2. Which open model would you try this on next?
3. What prior work should we read that does something close to this?

Hard pushback is welcome. Thanks!

1 post - 3 participants

[Read full topic](https://discuss.huggingface.co/t/dynamic-beads-one-tag-per-token-sets-code-length-embedding-size-and-layer-depth-1-4x-faster-prompt-reading-on-qwen3-8-27b/192802)
