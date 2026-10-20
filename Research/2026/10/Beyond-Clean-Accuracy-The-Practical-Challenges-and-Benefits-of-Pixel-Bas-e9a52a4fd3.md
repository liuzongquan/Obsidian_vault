---
title: "Beyond Clean Accuracy: The Practical Challenges and Benefits of Pixel-Based Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24290"
tags: ["像素语言模型", "排版鲁棒性", "跨语言迁移"]
---

# Beyond Clean Accuracy: The Practical Challenges and Benefits of Pixel-Based Language Models

系统评估像素级语言模型微调行为，发现其训练更慢但抗排版噪声更强、跨语言迁移准确率更高。

[阅读原文](https://arxiv.org/abs/2610.24290)

## 内容

arXiv:2610.24290v1 Announce Type: new
Abstract: Pixel-based language models process rendered text without relying on a fixed subword vocabulary, offering a promising approach to noisy and multilingual inputs. However, their practical value depends on whether they can be reliably adapted to downstream tasks. To this end, we systematically examine this question through fine-tuning behavior, typographical robustness, and zero-shot crosslingual transfer. Under our tested settings, pixel-based models require longer training and broader labelled-data coverage than text-based models, while delayed learning and learning-rate-dependent failures make adaptation less reliable. Our analyses further suggest that task-relevant information is less readily accessible in pretrained pixel representations, placing greater demands on fine-tuning. Once successfully adapted, however, pixel-based models lose substantially less accuracy under typographical noise and achieve higher target-language accuracy than English-pretrained text-based counterparts on two crosslingual benchmarks, despite weaker clean English performance. Together, these findings reveal a central trade-off: replacing tokenization with rendering reduces sensitivity to corrupted and unfamiliar inputs, but shifts a central bottleneck to downstream adaptation.
