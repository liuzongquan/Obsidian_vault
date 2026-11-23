---
title: "Looking Right Is Not Being Right: Evaluating the Geometry of Agent-Built 3D Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26937"
tags: ["3D场景重建", "智能体自检", "几何误差报告"]
---

# Looking Right Is Not Being Right: Evaluating the Geometry of Agent-Built 3D Scenes

提出参照激光扫描的3D场景几何评分，GPT-6 Astra纯视频得分51.4，几何误差报告可提升修正收益。

[阅读原文](https://arxiv.org/abs/2611.26937)

## 内容

arXiv:2611.26937v1 Announce Type: new
Abstract: Vision-language agents can reconstruct rooms from video as editable 3D scenes, but convincing renders do not establish geometric accuracy. We introduce a scan-referenced evaluation and use controlled experiments to study reconstruction accuracy, the role of geometric inputs, and agents' ability to verify and correct their scenes. Our geometric score measures surface, depth, and furniture placement agreement with laser scans of 30 real rooms on a 0-100 scale. The strongest tested agent, GPT-6 Astra, scores 51.4 from video alone, while a dense reconstruction from the same video scores 75.9. Given the point cloud used for that reconstruction, Astra produces an editable scene that scores within three points of it. Agents also inherit input errors: rescaling the supplied geometry changes scene scale almost proportionally. During revision, viewing renders improves appearance more consistently than geometry. Logs of their tool calls show that agents repeatedly measure their inputs but rarely compare them with the scenes they build. To provide this missing check, we introduce a geometric error report that compares each saved scene with the agent's input points and lists the largest discrepancies. Without new geometric evidence, the report raises the revision gains of GPT-6.1 Terra and Sol by 3.9 and 5.5 points over concurrent controls.
