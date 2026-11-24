---
title: "Three shipped generative systems, used seriously: what held and what did not"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-24T20:11:45+08:00"
link: "https://discuss.huggingface.co/t/three-shipped-generative-systems-used-seriously-what-held-and-what-did-not/192456"
tags: ["Suno v6", "MiniMax H3", "生成系统评测"]
---

# Three shipped generative systems, used seriously: what held and what did not

用户实测已上线生成系统，比较Suno v6两次生成差异、MiniMax语音与H3视频在物理一致性上的缺陷。

[阅读原文](https://discuss.huggingface.co/t/three-shipped-generative-systems-used-seriously-what-held-and-what-did-not/192456)

## 内容

I have been running one test on shipped generative systems: use the thing like a person would, then try to make the output break at the seam.

Three verdicts so far, each cut to 50 to 60 seconds, each with the reasons it got:

1. Suno v6, same prompt twice. Take 2 is craft: a weary vocal, a chorus that actually lifts. Take 1 is slop: session singer, quantized drums, a hook that never lands. Same model, same prompt. The difference was the roll, not the prompt.
2. Text to speech acting, one line, two engines. MiniMax speech-2.8-hd lands the sentence (decrescendo into a deadpan ending). VoxCPM reads at uniform pace and volume, no pause after the key word. The laugh lands by accident.
3. Video generation, 5 seconds (MiniMax H3, 768p). The frame sells it, the physics does not: the hand clips through the cassette instead of gripping it, and by 3.5s the cassette is a flat perforated bar. Same test on ANERNEQ, billed as the world’s most realistic AI film: fingers fuse into a drum rim, props change shape between shots, a dead fox never breathes.

Archive with the cuts, the source audio and the full reasons: <https://slop-audit.surge.sh>

Two things I hold myself to: I judge published output, not internals, and I only report a failure I can point at on a timeline. If you think one of these calls is wrong, tell me where the seam is and I will re-run it.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/three-shipped-generative-systems-used-seriously-what-held-and-what-did-not/192456)
