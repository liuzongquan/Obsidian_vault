---
title: "DIP-CAD: A Design-Intent-Preserving Agent Harness for Parametric CAD Modeling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.22688"
tags: ["DIP-CAD", "参数化CAD", "设计意图"]
---

# DIP-CAD: A Design-Intent-Preserving Agent Harness for Parametric CAD Modeling

提出保留设计意图的CAD智能体框架DIP-CAD，在静态生成与参数编辑评测中提升mIoU。

[阅读原文](https://arxiv.org/abs/2609.22688)

## 内容

arXiv:2609.22688v2 Announce Type: replace
Abstract: Parametric CAD modeling requires not only matching the target shape, but also preserving design intent after parameter editing. However, most existing methods focus on improving static shape generation accuracy, while the dependencies that govern later edits are often overlooked. To tackle this issue, we present DIP-CAD, a design-intent-preserving agent harness for generating parametric CAD model from image. DIP-CAD combines vision-language model reasoning with CAD kernel operations to construct dependencies that encode the design intent. In parametric CAD, these dependencies are mainly established through geometry references in modeling commands and constraints in parametric sketches. At command level, ID-based explicit geometry reference binds modeling commands to selected faces, edges, or vertices. At sketch level, local-coordinate bridge ensures accurate sketch placement, providing the basis for correctly establishing sketch constraints. Constraints among sketch primitives and constraints to external projected geometry further preserve both internal sketch relationships and dependencies on existing geometry. To providing a more comprehensive data foundation for parametric CAD modeling tasks, we introduce the Geometry Explicit Reference Dataset (GERD), whose structured data format links stepwise modeling commands to intermediate CAD models through explicit geometry references. On GERD-EVL and a DeepCAD test subset, DIP-CAD improves mIoU for static model generation by 11.1% and 5.6%, respectively. In parameter-editing evaluations, the corresponding mIoU improvements are 7.0% and 4.2%. Case studies further demonstrate how parameter edits drive shape update while preserving design intent.
