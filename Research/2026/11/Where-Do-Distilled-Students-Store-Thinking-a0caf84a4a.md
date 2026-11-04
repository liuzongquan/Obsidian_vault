---
title: "Where Do Distilled Students Store Thinking?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04141"
tags: ["知识蒸馏", "LoRA子空间", "思维链"]
---

# Where Do Distilled Students Store Thinking?

比较三对教师蒸馏学生的LoRA适配器，定位与思考行为相关的共享子空间并验证移除后行为基本关闭。

[阅读原文](https://arxiv.org/abs/2611.04141)

## 内容

arXiv:2611.04141v1 Announce Type: new
Abstract: Small students degrade on large reasoning models' (LRMs') long solutions, so recent work shortens them by interpolating an LRM with a short-answer model at ratio $\lambda$. We ask what student weights retain when this teacher stops thinking, comparing LoRA adapters of three students from three teacher pairs at each $\lambda$. In each pair, the adapters' update subspace shifts most where the teacher stops thinking and solutions shorten most, locating the change without attributing it. We identify a shared adapter subspace tied to thinking-like behavior (reflective markers, monologue format and long solutions). Shared by adapters before that point, it keeps about half (post hoc) while one pair's teacher halves its solutions but keeps its think tag, and largely empties after thinking stops. Removing it largely turns this behavior off for every pair, student and benchmark. Only in that pair and one other student does it leave clearly fewer markers than removing the update's top components; elsewhere, same-energy random directions often nearly match it. Grafted into a short-answer student at twice its weight, it turns early markers (a post hoc count) on, like the whole update, but the student rarely finishes. Our work identifies a weight subspace tied to distilled thinking-like behavior.
