---
title: "On the Price of Privacy for Language Identification and Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07238"
tags: ["差分隐私", "语言生成", "理论下界"]
---

# On the Price of Privacy for Language Identification and Generation

理论分析差分隐私对语言识别与生成的影响，指出生成代价取决于是否存在公开见证界。

[阅读原文](https://arxiv.org/abs/2604.07238)

## 内容

arXiv:2604.07238v2 Announce Type: replace-cross
Abstract: Large language models train on sensitive user data, so we ask what differential privacy (DP) costs in language learning. We study private language identification and generation in the agnostic statistical setting. For identification, privacy is free: at every fixed $\varepsilon$, pure DP and $(\varepsilon,\delta)$-DP with $\delta\ge n^{-O(1)}$ keep the non-private rate $\exp(-r(n))$ for every $r(n)=o(n)$. For generation, the price depends on what is public. With a public witness bound, pure DP loses at most a factor $\Theta(\min\{1,\varepsilon\})$ in the exponent, and on suitable two-language collections the optimal rate is $\exp(-\Theta(\min\{1,\varepsilon\}\,n))$. Without such a bound, pure DP can lose the exponential rate itself, already for two languages: every rate $\exp(-o(n))$ stays achievable, but no exponential rate is. On these collections, $(\varepsilon,\delta)$-DP keeps an exponential rate if and only if $\log(1/\delta)=o(n)$. Three facts about pure DP drive the proofs. It turns a robustness margin into an exponentially small error. It obeys a private form of Le Cam's two-point bound. And it cannot see the absence of a string.
