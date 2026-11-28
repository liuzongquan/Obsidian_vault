---
title: "Bytepiece 0.8.0：更高效的Unigram Tokenizer"
source: "苏剑林 科学空间"
category: "Research"
score: 82
published: "2026-11-28T12:17:00+08:00"
link: "https://spaces.ac.cn/archives/12024"
tags: ["Bytepiece", "Unigram", "分词器"]
---

# Bytepiece 0.8.0：更高效的Unigram Tokenizer

苏剑林发布Bytepiece 0.8.0，借助Kimi重写低效实现，提升Unigram分词器的训练速度与压缩率。

[阅读原文](https://spaces.ac.cn/archives/12024)

## 内容

从算法上来看，常用的Tokenizer可以分为BPE和Unigram两种。当前的主流无疑是BPE，大体上是因为在主流实现上（比如[SentencePiece](https://github.com/google/sentencepiece)），BPE的压缩率通常更高。然而，我们三年前的[BytePiece](https://kexue.fm/archives/9752)已经否定了这个结果，在笔者所提的BNLM训练算法上，Unigram有着比BPE更高的压缩率和更快的训练速度！

不过，受限于笔者的编程能力，当年BytePiece的实现本身还是很低效的，没能推动Unigram的普及。现在有了AI，编程自然不是困难了，所以这两天“一时兴起”，决定让Kimi好好升级一下BytePiece。

**Github：<https://github.com/bojone/bytepiece>**

[[...]](https://spaces.ac.cn/archives/12024 "Bytepiece 0.8.0：更高效的Unigram Tokenizer")
