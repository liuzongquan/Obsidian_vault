---
title: "MedUP: Bridging Medical Understanding and Perception with Adaptive Region Tokens"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.10635"
tags: ["MedUP", "区域token", "医学VLM"]
---

# MedUP: Bridging Medical Understanding and Perception with Adaptive Region Tokens

提出保真度约束自适应区域token的医学VLM MedUP，在自建MedGround-Bench上比Citrus-V高20.54 Dice且残差码少58.5%。

[阅读原文](https://arxiv.org/abs/2608.10635)

## 内容

arXiv:2608.10635v3 Announce Type: replace-cross
Abstract: Medical vision-language models (Med-VLMs) have advanced clinical question answering and report generation, yet their language understanding remains decoupled from spatial perception. Existing approaches represent locations as coordinates, invoke external segmentors, or decode masks through separate branches, none of which allow regions to be read, generated, and composed inside the language sequence itself. Discrete mask tokens resolve this by encoding masks into the language vocabulary, but existing tokenizers assign a fixed token budget to every mask: a short budget loses boundary detail on irregular lesions, whereas a long budget wastes sequence capacity on smooth organs. Treating these mask tokens as standalone outputs also leaves region perception uncoupled from clinical reasoning. We present \textbf{MedUP}, a medical VLM that bridges understanding and perception through \textbf{fidelity-constrained adaptive region tokens}. Its region tokenizer, \textbf{UniMedTok}, supervises cumulative residual-code prefixes and assigns each training mask the shortest prefix that preserves reconstruction fidelity. This adaptive interface allows the VLM to interleave text and variable-length region spans so that anatomical descriptions guide region perception and localized region evidence grounds clinical answers. Across our five-task \textbf{MedGround-Bench} evaluation, MedUP outperforms the strongest text-prompt baseline Citrus-V by 20.54 Dice points on 260K referring segmentation queries while using 58.5\% fewer residual codes per region than the full budget, and achieves 41.54 zero-shot Dice on the external MeCoVQA.
