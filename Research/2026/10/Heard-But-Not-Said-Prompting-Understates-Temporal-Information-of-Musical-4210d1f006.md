---
title: "Heard But Not Said: Prompting Understates Temporal Information of Musical Moments in Frozen Large Audio-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29256"
tags: ["音乐时序", "音频语言模型", "探针"]
---

# Heard But Not Said: Prompting Understates Temporal Information of Musical Moments in Frozen Large Audio-Language Models

研究冻结大型音频语言模型对音乐时刻的时序信息，发现提示法低估了模型可验证但难定位的能力。

[阅读原文](https://arxiv.org/abs/2610.29256)

## 内容

arXiv:2610.29256v1 Announce Type: cross
Abstract: Large audio-language models (LALMs) understand music, yet struggle to locate a described moment in time. We ask whether this reflects missing temporal information or a bottleneck in how the time span is extracted. Using a paired-query probe built from Slakh2100 stem activations, we attach a state query (e.g., ``only piano and bass are playing'') and a change query (e.g., ``the guitar drops out, leaving piano and bass'') to the same span and vary how much preceding audio the model is shown. Across frozen LALMs, three ways of extracting the span ask different questions: full-track prompting asking whether the model can say when; windowed yes/no scoring asking whether it verifies the moment when handed the segment, and whether it needs what came before; attention asking whether it can find the moment on its own. State queries score above baseline without context, while change queries improve with preceding context in most short-segment models; 30s padded encoders show no comparable recovery. Prompting and attention expose almost none of this. Prompting failures thus understate what LALMs can verify, though not what they can locate, by an amount set by query type and encoder.
