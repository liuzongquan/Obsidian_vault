---
title: "Structured Maps for Landmark-Based Route Instructions with LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36582"
tags: ["路径导航", "SVG结构化文本", "地标选择"]
---

# Structured Maps for Landmark-Based Route Instructions with LLMs

提出用SVG结构化文本表示地图数据供LLM选择地标，效果与PNG图像输入相当或更好，微调小模型可达高准确率。

[阅读原文](https://arxiv.org/abs/2610.36582)

## 内容

arXiv:2610.36582v1 Announce Type: new
Abstract: To generate landmark-based route instructions, models must understand both map geometry and human landmark preferences. Although large language models (LLMs) show great abilities in language tasks, the best way to structure map data for these models is not yet established. This paper proposes a structured text representation for landmark selection tasks in route navigation, utilizing SVG format to encode spatial features. The structured text maintains a geometric connection with rendered map images, allowing language models to directly access spatial and semantic data. Using a new dataset created from human-written route descriptions and OpenStreetMap data, we evaluate models on two tasks: landmark selection at turns and around destinations. Experiments with five LLMs show that the proposed structured text input performs as well as or better than image-based PNG inputs. In addition, task-specific fine-tuning enables smaller local LLMs to effectively leverage map layouts to achieve high selection accuracy. These results demonstrate that structured text is an efficient and lightweight interface for spatial reasoning in human-oriented navigation.
