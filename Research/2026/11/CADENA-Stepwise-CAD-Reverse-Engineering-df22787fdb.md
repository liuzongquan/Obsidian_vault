---
title: "CADENA: Stepwise CAD Reverse Engineering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00799"
tags: ["CADENA", "CAD逆向工程", "逐步建模"]
---

# CADENA: Stepwise CAD Reverse Engineering

逐步生成CAD操作序列并在每步比对几何，提出机械零件逆向基准CADENA-Bench。

[阅读原文](https://arxiv.org/abs/2608.00799)

## 内容

arXiv:2608.00799v2 Announce Type: replace
Abstract: Computer-Aided Design (CAD) underpins modern engineering, yet converting existing shapes into editable models still demands substantial expert effort. Most AI systems emit the entire CAD program in a single pass, never inspecting the intermediate geometry. In contrast, human engineers build a part feature by feature, checking after each operation what remains to be modeled. We introduce CADENA (Spanish for "chain"), a model that reconstructs a 3D mesh as a parametric CAD program, growing its sequence of operations one at a time and comparing the target with the currently predicted geometry at every step. We also address the lack of benchmarks for evaluating reverse-engineering methods on mechanical parts, introducing CADENA-Bench, a benchmark that measures performance across categories of mechanical parts. CADENA outperforms prior methods on CADENA-Bench and on the DeepCAD, Fusion 360, and MCB datasets. Code is available at https://github.com/zhemdi/cadena, model weights at https://huggingface.co/kulibinai/cadena, and CADENA-Bench at https://huggingface.co/datasets/kulibinai/cadena-bench.
