---
title: "Tree Plurality Veto: Voting in Few Rounds with Efficient Communication and Low Metric Distortion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24456"
tags: ["TreePV", "投票协议", "度量扭曲"]
---

# Tree Plurality Veto: Voting in Few Rounds with Efficient Communication and Low Metric Distortion

提出TreePluralityVeto投票协议，r轮内扭曲度不超过2r-1且通信量低于完整排序方案。

[阅读原文](https://arxiv.org/abs/2610.24456)

## 内容

arXiv:2610.24456v1 Announce Type: cross
Abstract: We consider the metric distortion framework for voting, where $n$ voters and $m$ candidates are embedded in an unknown metric space. A voting rule selects a candidate using only voters' ordinal preferences, and its distortion is the worst-case ratio between the social cost of the selected candidate and the minimum social cost. We study how round complexity trades off against total communication in deterministic voting protocols with low distortion. Deterministic rules can achieve the optimal distortion of $3$ in one round by eliciting complete rankings using $\Theta(nm\log m)$ bits, while a direct sequential implementation of PluralityVeto achieves the same distortion using only $O(n\log m)$ bits but requires $\Theta(n)$ rounds.
Our main result is TreePluralityVeto, a deterministic voting protocol that, for every $r\ge 2$, achieves distortion at most $2r-1$ using at most $r$ rounds and $O(n\log m+n s^{1/(r-1)}\log s)$ bits of total communication, where $s = \min\{n, m\}$. The protocol runs PluralityVeto on a hierarchical partition of the voters, collecting restricted rankings in parallel at each level. The branching factor controls the tradeoff between rounds and communication, and a matching-based analysis shows that each level increases the distortion bound by at most $2$.
