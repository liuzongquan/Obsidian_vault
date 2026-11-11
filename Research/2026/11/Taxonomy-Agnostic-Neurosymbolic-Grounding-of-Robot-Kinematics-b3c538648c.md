---
title: "Taxonomy-Agnostic Neurosymbolic Grounding of Robot Kinematics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13850"
tags: ["URDF2Ontology", "OWL本体", "神经符号"]
---

# Taxonomy-Agnostic Neurosymbolic Grounding of Robot Kinematics

用LLM将URDF文件自动转为带语义的OWL本体，通过图裁剪与双轨架构支撑机器人能力推理。

[阅读原文](https://arxiv.org/abs/2611.13850)

## 内容

arXiv:2611.13850v1 Announce Type: new
Abstract: While symbolic reasoning for task allocation requires grounding a robot's physical capabilities, standard Unified Robot Description Format (URDF) files provide only low-level kinematics without the formal semantic context needed for reasoning. We present URDF2Ontology, an automated, taxonomy-agnostic neurosymbolic framework that transforms raw URDF files into populated, grounded OWL ontologies. It leverages a Large Language Model (LLM) for targeted semantic reasoning, coupled with an iterative sequential graph-purging mechanism to prevent context window saturation. To process complex kinematic structures, it employs a morphology-aware dual-track architecture featuring a bottom-up Tree Track for branching assemblies and a top-down Chain Track for serial limbs. Guided by neurosymbolic guardrails, the framework extracts functional sub-graphs and asserts populated ontologies aligned with arbitrary user-provided taxonomies. Empirical evaluation across a diverse fleet of heterogeneous robots demonstrates strong schema alignment, valid structural extraction, and a significant reduction in manual domain authoring overhead.
