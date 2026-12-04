---
title: "An Ordinal Theory of Robinson Spaces: From Single-Peaked Preferences to Forbidden Patterns"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04370"
tags: ["Robinson空间", "单峰偏好", "复杂度"]
---

# An Ordinal Theory of Robinson Spaces: From Single-Peaked Preferences to Forbidden Patterns

建立严格Robinson空间的序数理论，给出O(n²)识别算法与固定顺序的禁用模式刻画，部分轮廓判定为NP完全。

[阅读原文](https://arxiv.org/abs/2612.04370)

## 内容

arXiv:2612.04370v1 Announce Type: cross
Abstract: We develop an ordinal theory of strict Robinson spaces based on preference profiles. For complete strict profiles in which every agent ranks itself first, our compatible orders are exactly the single-peaked axes. The additional issue specific to Robinson realizability is whether all individual comparisons can be represented simultaneously by one symmetric dissimilarity. We encode this condition in a preference-profile digraph: its acyclicity is equivalent to the existence of a strict symmetric realization, and, for an acyclic profile, compatible orders are precisely the Robinson-compatible orders of every such realization. The narcissistic structure reduces recognition to testing an axis determined by any last-ranked agent. Together with the constraint digraph, this gives an $O(n^2)$-time algorithm, matching the known $O(mn)$ bound for general single-peaked consistency when $m=n$. For partial profiles, we show that compatibility with a fixed order is equivalent to acyclicity of the corresponding constraint digraph, whereas deciding whether some compatible order exists is NP-complete. Thus, an analogous hardness remains when agents and alternatives coincide, self-firstness is imposed, and the completion must admit a global symmetric realization. Our principal structural contribution is an exact forbidden-pattern characterization for a fixed order: the closed constraint digraph of a locally coherent partial profile is cyclic if and only if its pivot comparisons contain a canonical pattern $P\_{2k}$, for some $k\geq2$. Every $P\_{2k}$ is deletion-minimal, and hence the canonical family is irredundant. We also connect the framework with stable roommates and globally ranked pairs.
