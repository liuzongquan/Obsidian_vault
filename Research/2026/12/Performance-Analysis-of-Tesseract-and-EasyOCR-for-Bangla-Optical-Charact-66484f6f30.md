---
title: "Performance Analysis of Tesseract and EasyOCR for Bangla Optical Character Recognition on the Novel Bangla CrossHair Dataset"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 64
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02779"
tags: ["OCR", "Bangla", "Tesseract"]
---

# Performance Analysis of Tesseract and EasyOCR for Bangla Optical Character Recognition on the Novel Bangla CrossHair Dataset

在自建Bangla-CrossHair数据集上对比Tesseract与EasyOCR的识别精度与推理速度。

[阅读原文](https://arxiv.org/abs/2612.02779)

## 内容

arXiv:2612.02779v1 Announce Type: cross
Abstract: This paper presents a comparative study of key metrics for OCR engines in Bangla language processing. PyTesseract (a Python wrapper for Tesseract OCR) and EasyOCR were benchmarked on a novel dataset, "Bangla-CrossHair," created for testing OCR engines. This dataset combines samples from "Bangla Text Detection and Recognition," "Bangla Handwritten Characters," and "Bangla Handwritten Words" datasets and includes diverse image types, such as blurred, clear, torn, and tilted. Results show EasyOCR outperforms PyTesseract in several scenarios, while PyTesseract consistently demonstrated faster processing. Since many OCR engines provide pre-trained capabilities, traditional metrics like training and validation accuracy are challenging to measure for some models, including PyTesseract. Instead, Character Level Accuracy, Word Level Accuracy, Levenshtein Distance, Character Error Rate, Word Error Rate, Precision, Recall, F1-Score, and Inference time were measured for an unbiased evaluation.
