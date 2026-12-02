---
title: "ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01524"
tags: ["ClassTell", "3D医学影像", "文本提示分类"]
---

# ClassTell: Universal Text-Promptable Finding Classification in 3D Medical Images

提出文本可提示的3D医学影像分类器ClassTell，按病灶自适应选择窗口，平均macro AUROC达82.4。

[阅读原文](https://arxiv.org/abs/2612.01524)

## 内容

arXiv:2612.01524v1 Announce Type: cross
Abstract: A radiologist reads a 3D scan at full resolution and chooses, for each finding, where to look: the kidney for a small cyst, the whole spleen to judge whether it is enlarged. Yet models that recognise many findings read all of them from the same views, fixed in advance: usually either the whole scan shrunk to a fixed grid, which loses fine detail, or a fixed list of organ crops. We introduce ClassTell, a universal text-promptable classifier for 3D medical images that reads each finding in its own window. Given a free-text finding such as "steatosis", it segments the structure where the finding would be seen ("liver"), named by an LLM or by the user, and scores the finding in a window around its own mask at native resolution. Trained only on public data, 65k annotated CT and MR images for segmentation and 38k report-CT pairs for classification, ClassTell sets a new state of the art in mean macro AUROC over five public test sets and an external cohort from University Hospital Bonn: its 82.4 exceeds the 77.4 of the strongest baseline, which trains mostly on private data. In our ablations, letting the encoder see a window around the structure instead of only its mask adds 3.2 points, while letting it see the whole scan shrunk to a fixed grid instead adds nothing; segmentation pre-training adds 7.7. Segmentation thus helps twice: it places the view and makes the features diagnostic. Code is available at: https://github.com/MIC-DKFZ/ClassTell
