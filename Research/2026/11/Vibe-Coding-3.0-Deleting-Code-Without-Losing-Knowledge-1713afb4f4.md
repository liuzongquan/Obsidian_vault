---
title: "Vibe Coding 3.0: Deleting Code Without Losing Knowledge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.17197"
tags: ["spotregen", "再生式软件", "代码再生"]
---

# Vibe Coding 3.0: Deleting Code Without Losing Knowledge

基于再生式软件七原语的单案例研究，用本地开源模型从再生包重建被删除模块，13次运行中4次通过验收并定位两处依赖声明缺口。

[阅读原文](https://arxiv.org/abs/2610.17197)

## 内容

arXiv:2610.17197v2 Announce Type: replace-cross
Abstract: When an agent can rewrite a program in minutes, code as the sole source of truth becomes questionable. Fowler proposed seven primitives of regenerative software, so that a module can be deleted and rebuilt without losing its knowledge. The open-source package spotregen implements them as records, a static check, and commands. For each unit it builds a regeneration bundle that holds everything but the implementation. This article is an exploratory single-case study on release 0.15.0 of spotregen itself. An earlier study on four large units accepted none of 39 runs, a floor effect that left the records untested. The present study climbs a ladder from boring to scary: three small units with characterisation tests and provenance written by hand, and the smallest earlier unit as a bridge. One local open-weight model rebuilt each deleted module from its bundle alone, under a protocol fixed in the release tag. The acceptance rule accepted 4 of 13 runs: all three of the smallest unit and one of a second unit. Two agent coders traced 4 of the 9 rejections to two gaps in the declared dependencies, which neither the static check nor the human review had found. At a gate with blind first ratings and a sealed seeded wrong proposal, the maintainer's final verdicts followed every proposal, the wrong one included, although his blind rating of it had been right. A worked example in the appendix takes a package of two functions through all seven primitives, from an empty directory to a module that a local model rebuilt from its bundle.
