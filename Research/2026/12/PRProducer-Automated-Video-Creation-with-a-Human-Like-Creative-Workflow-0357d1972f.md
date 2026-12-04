---
title: "PRProducer: Automated Video Creation with a Human-Like Creative Workflow"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05608"
tags: ["PRProducer", "视频创作", "工具调用"]
---

# PRProducer: Automated Video Creation with a Human-Like Creative Workflow

提出PRProducer模拟专业剪辑工作流，构建CreativePR数据集，自动生成可编辑视频项目。

[阅读原文](https://arxiv.org/abs/2612.05608)

## 内容

arXiv:2612.05608v1 Announce Type: new
Abstract: Video creation is a creative process central to applications such as advertising, marketing, and digital storytelling. However, building an automated system that faithfully translates user intentions into editable video projects remains challenging. Although recent approaches employ video generation models and multimodal large language models to assist video creation, they often simplify professional editing workflows, limiting control over composition and subsequent editing. To address these limitations, we introduce PRProducer, an automated video creation system that follows the creative workflow of professional editors. Through four specialized components, PRProducer collects assets based on user instructions, organizes them into a nested sequence hierarchy, and formulates editing guidance for each asset according to the available content and editing goals. Conditioned on this guidance and the current composition, it predicts and executes tool calls to progressively compose an editable video project. To equip the system with tool-use capabilities, we construct CreativePR, a dataset of 10,504 video projects with annotated operation traces spanning diverse creation tasks and visual styles, enabling the model to learn professional editing procedures. Extensive experiments demonstrate that PRProducer outperforms existing methods across diverse video creation and composition tasks, enabling non-specialists to create high-quality, editable videos.
