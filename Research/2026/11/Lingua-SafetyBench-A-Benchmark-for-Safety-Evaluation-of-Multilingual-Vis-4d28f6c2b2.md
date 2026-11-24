---
title: "Lingua-SafetyBench: A Benchmark for Safety Evaluation of Multilingual Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.22737"
tags: ["Lingua-SafetyBench", "多语言安全", "VLLM评测"]
---

# Lingua-SafetyBench: A Benchmark for Safety Evaluation of Multilingual Vision-Language Models

构建覆盖10种语言、10万图像文本对的多语言多模态安全基准，揭示高资源语言与非高资源语言的安全差异。

[阅读原文](https://arxiv.org/abs/2601.22737)

## 内容

arXiv:2601.22737v3 Announce Type: replace
Abstract: The robust safety of Vision-Language Large Models (VLLMs) against joint multilingual and multimodal threats remains severely underexplored. Current benchmarks typically isolate these dimensions, being either multilingual but text-only, or multimodal but monolingual. While recent red-teaming efforts attempt to bridge this gap by rendering harmful prompts as images, their overreliance on typography-style visuals and lack of semantically grounded image-text pairs fail to capture realistic cross-modal interactions under multilingual and multimodal conditions. To address this, we introduce Lingua-SafetyBench, a comprehensive benchmark of 100,440 harmful image-text pairs spanning 10 languages. Crucially, Lingua-SafetyBench explicitly partitions data into Image-Dominant and Text-Dominant subsets to precisely disentangle sources of risk. Extensive evaluations reveal that current VLLMs retain non-negligible vulnerabilities under these joint inputs. Furthermore, analyzing modality-language interactions uncovers a striking asymmetry: on average, Image-Dominant Risk poses greater threats in High-Resource Languages (HRLs), whereas models are more vulnerable in Non-High-Resource Languages (Non-HRLs) under Text-Dominant Risk. Finally, a controlled study on the Qwen series demonstrates that while model scaling and iterative upgrades improve overall safety, they disproportionately benefit HRLs. This exacerbates the safety disparity between HRLs and Non-HRLs under Text-Dominant Risk, highlighting that achieving robust safety requires dedicated language- and modality-aware alignment strategies beyond mere scaling. Our data and code are available at https://github.com/zsxr15/Lingua-SafetyBench. Warning: This paper contains examples with unsafe content.
