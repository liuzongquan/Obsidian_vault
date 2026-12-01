---
title: "技术上看，文心  Unlimited SVG 走的是和 Diffusion 完全不同的路。\n\n传统 VectorFusion、DiffSketcher 等方案，靠预训练图像模型视觉先验，逐步去噪、反复..."
source: "向阳乔木(@vista8)"
category: "技术工程"
score: 82
published: "2026-12-01T11:33:47+08:00"
link: "https://x.com/vista8/status/2127607064885371024"
tags: ["文心SVG", "矢量图生成", "KOL解读"]
---

# 技术上看，文心  Unlimited SVG 走的是和 Diffusion 完全不同的路。

传统 VectorFusion、DiffSketcher 等方案，靠预训练图像模型视觉先验，逐步去噪、反复...

KOL解析百度Unlimited SVG用语言模型直接生成SVG代码，可重建论文排版与工程图。

[阅读原文](https://x.com/vista8/status/2127607064885371024)

## 内容

技术上看，文心 Unlimited SVG 走的是和 Diffusion 完全不同的路。  
  
传统 VectorFusion、DiffSketcher 等方案，靠预训练图像模型视觉先验，逐步去噪、反复迭代才能出一张矢量图。模型大，算力要求高，门槛高。  
  
Unlimited SVG 让语言模型直接读懂图像的结构、空间关系和元素逻辑，再把物体、轮廓、层级写成 SVG 代码。  
  
SVG 本来就是连接语言和视觉的天然桥梁。  
  
这个模型有 GPT-6.2 级的视觉感知，知道哪些是重点、哪些细节可以舍掉，神似而形简。  
  
输出的 token 很少，和 Diffusion 很不一样，而适用范围也更大。  
  
甚至能重建排版复杂的 PDF 论文、CAD 工程图、建筑图纸和户型图，不只是停留在矢量图标和 Logo 上。  
  
对具身智能也有帮助，坐标、分组、图层顺序如果都能显式表达，意味着机器理解物体位置和部件关系有了更结构化的输入，这也是 LLM 迈向物理 AI 的重要一步。  
  
不多说，等我本地部署，实测后再跟大家反馈。  
  
Github地址：[github.com/baidu/Unlimite…](https://github.com/baidu/Unlimited-SVG)  
  
HuggingFace地址：[huggingface.co/baidu/Unlimite…](https://huggingface.co/baidu/Unlimited-SVG)

💬6🔄9❤️70👀7613📊30
