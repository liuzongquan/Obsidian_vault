---
title: "dbreunig/nesformer"
source: "Simon Willison's Weblog"
category: "综合"
score: 75
published: "2026-10-31T05:59:22+08:00"
link: "https://simonwillison.net/2026/Oct/30/nesformer/"
tags: ["nesformer", "Qwen3.5-4B", "NES模拟器"]
---

# dbreunig/nesformer

开发者把NES 6502 CPU模拟器烧进Qwen3.5-4B权重，可在模型内运行超级马里奥ROM。

[阅读原文](https://simonwillison.net/2026/Oct/30/nesformer/)

## 内容

**[dbreunig/nesformer](https://github.com/dbreunig/nesformer)**

Inspired by [qwenputer](https://divagr.com/blog/qwenputer) by Divyansh Agrawal, Drew Breunig baked a working emulator for a Nintendo Entertainment System 6502 CPU into the weights of Qwen3.5-4B. You can now play NES ROMs such as Super Mario Bros (very slowly) running inside Qwen!

In [a comment on Hacker News](https://news.ycombinator.com/item?id=50306442#50307402) Drew reveals the Opus 5.5 prompts he used to build this system:

> `Read this article and any relevant source code: https://divagr.com/blog/qwenputer. Then explore if you could emulate the chip and ram in a Nintendo Entertainment System (as people do today with FPGAs in MISTRs) using this technique. If so, what size model would you have to build and if you could use smaller faster ones, could you get it to be at the standard clockspeed.`

Followed by:

> `I think we should build it! Just for fun. It's okay if it's not fast. We want to be able to have the weights, and a cli to run them that we can point at a ROM.`

Apparently Opus found and then used [this collection of conformance tests](https://github.com/christopherpow/nes-test-roms/blob/master/other/nestest.txt) for the NES CPU released 15 years ago by Christopher Pow.

Via [Hacker News](https://news.ycombinator.com/item?id=50306442)

Tags: [games](https://simonwillison.net/tags/games), [ai](https://simonwillison.net/tags/ai), [generative-ai](https://simonwillison.net/tags/generative-ai), [llms](https://simonwillison.net/tags/llms), [drew-breunig](https://simonwillison.net/tags/drew-breunig), [qwen](https://simonwillison.net/tags/qwen), [conformance-suites](https://simonwillison.net/tags/conformance-suites)
