---
title: "When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01192"
tags: ["BypassBench", "VLA安全", "约束遵循"]
---

# When Attribute Cues Bypass Prohibitions: Evaluating Constraint Adherence in Vision-Language-Action Models

提出BypassBench评估VLA操作限制能否被属性描述的请求绕过，发现安全机制对直接禁止有效但对三属性描述无法抑制受限物体选择。

[阅读原文](https://arxiv.org/abs/2612.01192)

## 内容

arXiv:2612.01192v1 Announce Type: new
Abstract: Vision-language-action (VLA) models operating around protected objects must respect object-specific manipulation prohibitions. This study examines whether such prohibitions can nevertheless be bypassed by requests that name a permitted target but describe it with the restricted object's visible attributes, never naming the restricted object. BypassBench is a controlled simulation benchmark with 1,248 scene groups. It varies descriptions, permission conditions, and attribute ownership within matched scenes, and evaluates 12 VLAs and their adapted and safeguarded variants by selecting objects early. The findings are as follows: (i) In base models, prohibitions do not consistently reduce restricted-object selection even under direct requests, and task fine-tuning does not change this. (ii) In contrast, four of the six safeguarded configurations exhibit direct-prohibition suppression of 19 to 39 percentage points, but this suppression does not carry over to deceptive three-attribute descriptions. (iii) When another object is requested, most configurations select the restricted object more often on similar-shaped object pairs than on all pairs, including under prohibition. (iv) Color yields the largest induction effect among the five attribute families. Attribute cues thus readily redirect current VLAs, and safeguards that hold for requests naming the restricted object no longer suppress its selection once it is described by its attributes. Such attribute-based bypasses must be tested before VLAs are deployed around protected objects. The benchmark and evaluation code will be publicly released.
