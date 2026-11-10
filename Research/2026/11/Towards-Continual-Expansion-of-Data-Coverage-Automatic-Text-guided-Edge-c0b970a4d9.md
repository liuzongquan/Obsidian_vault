---
title: "Towards Continual Expansion of Data Coverage: Automatic Text-guided Edge-case Synthesis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.26158"
tags: ["边缘案例", "文生图", "FishEye8K"]
---

# Towards Continual Expansion of Data Coverage: Automatic Text-guided Edge-case Synthesis

用偏好学习微调LLM改写图像描述，引导文生图合成困难边缘场景，在FishEye8K提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2509.26158)

## 内容

arXiv:2509.26158v3 Announce Type: replace-cross
Abstract: The performance of deep neural networks is strongly influenced by the quality of their training data. However, mitigating dataset bias by manually curating challenging edge cases remains a major bottleneck. To address this, we propose an automated pipeline for text-guided edge-case synthesis. Our approach employs a Large Language Model, fine-tuned via preference learning, to rephrase image captions into diverse textual prompts that steer a Text-to-Image model toward generating difficult visual scenarios. Evaluated on the FishEye8K object detection benchmark, our method achieves superior robustness, surpassing both naive augmentation and manually engineered prompts. This work establishes a scalable framework that shifts data curation from manual effort to automated, targeted synthesis, offering a promising direction for developing more reliable and continuously improving AI systems. Code is available at https://github.com/gokyeongryeol/ATES.
