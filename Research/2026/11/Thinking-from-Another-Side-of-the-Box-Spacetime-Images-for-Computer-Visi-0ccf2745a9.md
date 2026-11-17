---
title: "Thinking from Another Side of the Box: Spacetime Images for Computer Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18671"
tags: ["时空图像", "视频表征", "位置论文"]
---

# Thinking from Another Side of the Box: Spacetime Images for Computer Vision

位置论文主张视频可按任意像素切面表示为时空图像，展示其在背景减除与相机平移速度估计上的初步实验。

[阅读原文](https://arxiv.org/abs/2611.18671)

## 内容

arXiv:2611.18671v1 Announce Type: new
Abstract: Computer vision methods for video understanding, such as object detection and tracking, inherit the way videos are captured and displayed: as successive frames processed sequentially. However, a video is an inhomogeneous 2D+time volume of pixels, named voxels, and frames are only one family of cuts through it. In this frame-based representation, static backgrounds introduce computational redundancy, and motion can only be understood across several frames. In this position paper, we study another family of cuts: spacetime images (STIs), obtained by sampling any set of pixels other than frames, for instance a line of pixels followed over time. Such images are familiar in narrow forms, from line-scan inspection and kymographs to spatiotemporal slices for motion analysis, but have received little attention as a general input representation for computer vision and are often limited to (x,t) or (y,t) cuts. We define new cuts leading to STIs in their general form, explain how to read their content, and show that a family of cuts tiles the video so that existing dense annotations transfer at no cost. We also detail how motion appears in an STI, spatially and in the frequency domain, and discuss applications such as walking pedestrians, deposited objects, and dynamic scenes. Two pilot experiments illustrate the representation. The first trains a segmentation network entirely in the spacetime domain, on transferred annotations, and performs background subtraction on CDnet 2014 close to supervised frame-based methods, without explicit temporal modeling. The second recovers the pan speed of a camera as a moving cut, identified by a simple criterion on the frequency spectrum of the resulting image, turning a temporal estimation problem into the choice of a cut. Our position is not that STIs should replace frames, but that slicing the video volume is a design variable worth studying in its own right.
