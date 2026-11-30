---
title: "Food Portion Estimation via 3D Object Scaling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2404.12257"
tags: ["食物份量估计", "3D模型缩放", "能量估算"]
---

# Food Portion Estimation via 3D Object Scaling

提出从2D食物图像结合3D食物模型与场景参考物估计相机与物体位姿来推算体积和热量，并发布SimpleFood45数据集，平均误差31.10千卡（17.67%）。

[阅读原文](https://arxiv.org/abs/2404.12257)

## 内容

arXiv:2404.12257v3 Announce Type: replace-cross
Abstract: Image-based methods to analyze food images have alleviated the user burden and biases associated with traditional methods. However, accurate portion estimation remains a major challenge due to the loss of 3D information in the 2D representation of foods captured by smartphone cameras or wearable devices. In this paper, we propose a new framework to estimate both food volume and energy from 2D images by leveraging the power of 3D food models and physical reference in the eating scene. Our method estimates the pose of the camera and the food object in the input image and recreates the eating occasion by rendering an image of a 3D model of the food with the estimated poses. We also introduce a new dataset, SimpleFood45, which contains 2D images of 45 food items and associated annotations including food volume, weight, and energy. Our method achieves an average error of 31.10 kCal (17.67%) on this dataset, outperforming existing portion estimation methods. The dataset can be accessed at: https://huggingface.co/datasets/purdueviperlab/SimpleFood45 and the code can be accessed at: https://gitlab.com/viper-purdue/monocular-food-volume-3d
