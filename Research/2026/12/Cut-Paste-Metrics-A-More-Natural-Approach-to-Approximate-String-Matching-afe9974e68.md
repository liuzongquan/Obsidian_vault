---
title: "Cut-Paste Metrics: A More Natural Approach to Approximate String Matching"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40130"
tags: ["字符串匹配", "cut-paste度量", "算法"]
---

# Cut-Paste Metrics: A More Natural Approach to Approximate String Matching

提出基于熵的cut-paste字符串匹配度量，允许子串重排，给出O(nk log m)时间与O(m(k+log m))空间算法。

[阅读原文](https://arxiv.org/abs/2611.40130)

## 内容

arXiv:2611.40130v1 Announce Type: cross
Abstract: Despite the breadth of application of approximate string matching, the current body of theoretical work [both in 1995 when this paper was written, and today] is largely based on a metric (the so-called edit metric) [or minor variations of it] which does not qualitatively reflect the principal processes through which strings change in applications. To remedy this, we introduce the notion of [entropy-based] cut-paste metrics, in which substring reordering can be accomplished at sublinear cost.
We then exhibit a specific cut-paste metric for which best matches can be practically computed. With a text string of length $n$, a search string of length $m$, and at most $k$ paste and insertion errors allowed, the text substring closest to the search string can be found in $O(n k\log m)$ time and $O(m(k+\log m))$ space, provided that the search string has a suffix tree of depth $O(\log m)$ (which is typical).
We furthermore demonstrate a non-symmetric cut-paste metric which allows best matches containing long gaps to be computed in the same time and space.
