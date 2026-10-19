---
title: "北大、VGI Labs和加州大学联合提出DynStream：首个大规模无位姿流式动态场景的高斯前馈重建框架"
source: "机器之心"
category: "综合"
score: 84
published: "2026-10-19T12:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651068408&idx=3&sn=7a8e71ff883912554fd6ae83b786e218"
tags: ["DynStream", "4D高斯重建", "流式前馈"]
---

# 北大、VGI Labs和加州大学联合提出DynStream：首个大规模无位姿流式动态场景的高斯前馈重建框架

北大、VGI Labs与UC Merced提出DynStream，可从无位姿视频流前馈重建持续更新的动态高斯场景。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651068408&idx=3&sn=7a8e71ff883912554fd6ae83b786e218)

## 内容

机器之心 2026-10-19 12:02 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4cc2efc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqGkDLiaGUCmZQvWvXcxgg7zKBZsrpZ9dNd6F8EygDNyr5Lg55p8G93YHvW3YFTJCwicd793cMBAzstI11BPjsCzAzajRob4x3uibI%2F0%3Fwx_fmt%3Djpeg)

从「无位姿长视频」到「可持续更新的动态三维场景」！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=efde6826&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqElqZ0GcgINP4V78xIEARSSDI7pRpUQpZAhGK6rr8zoMJM3icYLohdHNhq93gll1YkHwsYaOO3tolCuL5QN5gAtJc46PnNgECQI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

随手拍一段街景，镜头在移动，行人在穿行，街道上的车也在开。如果要边拍边重建这个变化的三维场景，麻烦就来了：未来画面还没到，如何分清哪些变化来自相机移动，哪些来自物体运动？随着镜头不断向前，如何将前一分钟重建的街道与后一分钟看到的路口准确拼接，避免场景错位或动态物体留下重影？当视频源源不断地输入时，系统又如何避免重复计算，让重建始终跟得上拍摄速度？

这些问题指向在线 4D 重建的三个核心挑战：增量处理、跨时间的全局一致性，以及动态场景的高保真表达。在线系统只能利用已经到达的画面持续更新场景，不仅需要准确重建局部几何，还必须保持相机轨迹、几何尺度和动态信息的一致性。

然而，现有方法往往难以兼顾这些要求：基于逐场景优化的方法需要反复迭代更新场景参数，速度太慢；离线前馈方法通常联合处理有限帧，计算与显存开销随输入规模增长，难以扩展到长视频；而许多前馈几何模型主要输出点云或深度，难以直接实现高保真渲染。

北京大学王选计算机研究所王勇涛团队和通视智能（VGI Labs）、UC Merced 联合推出的工作 DynStream 围绕这一问题提出在线流式 4D 高斯前馈重建框架。输入未提供相机位姿的 RGB 在线视频流，模型前馈输出相机轨迹，以及持续更新的可用于渲染的动态场景表示。方法按时间分块处理视频，通过前馈推理完成局部重建，再将各块接入统一的世界坐标系，推理时无需重跑全部场景或针对每个场景重新优化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d5bd6e5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqGIhklLDIic4MCa8bJZax6zOOJEf52ZpkyKyviasicWC7td6NzwicCEWhz7755k9ZeIR8HR1Qc5KG2vl5UfkqeFao4EicNYg30gojZg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* 论文链接：<https://arxiv.org/pdf/2610.09720>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=246636d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFAufzohFFaZV7wEFSaOliaBG2BibvHXibrhbXVsGibwDpDpLa6xg4PXpIxfvLX5gQQicsliaMMx7N8gfUpCaMIveHY5yR2PgaHIsEia8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1｜DynStream 的输入与输出。模型将连续视频输入逐步转化为统一高斯场景表示，同时支持室内室外动静态场景重建。右上为论文展示的 2206 米驾驶场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9199e50f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F5L8bhP5dIqHfeuJvI1vT9D3Ba7fvJsNXL74oO7ewOBDlxviblmOicMCia3oG9xUeMztEo6yiaic1WAcG6CwfRyyibMWKGLicSVcmhSFhaSw6EIDhn8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

图 2 | DynStream 在线前馈重建的室内外场景展示

KITTI 长驾驶序列在线前馈重建 demo

方法拆解，从局部重建到全局场景

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=badeed2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqH2nXakHZusuiaZsSmwfueqhf69KYwuwSfC5ZpDicgjsYFupmrhAKg3ogDbQWXYcq1iakicxHH5Jex66ibWibs4WdO4t7RRv6Mickp7ag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3｜整体流程。视频按时间顺序分块，因果注意力骨干网络预测相对位姿与局部高斯表示；局部场景逐步对齐到全局场景，动态高斯则在对应时刻参与渲染。

DynStream 主要通过以下三个模块解决长视频在线 4d 重建问题：

局部在线重建模块。由于输入是一段可长达几分钟横跨数千米的长视频，网络中的 attention 层计算开销会随输入帧数快速上升，DynStream 首先将输入视频帧按照时间顺序分成若干固定长度的块（chunk），对于到来的视频帧，先通过在线网络在对应视频块内做前馈重建，重建出局部的场景。分块重建的好处在于网络不再需要实现困难的长视频全局信息融合，而是先专注于重建局部场景，再通过场景融合模块把局部场景聚合成一致的全局场景。

无需额外计算的全局聚合模块。对于大规模场景的前馈重建，由于网络在不同视频块预测的局部场景存在一个 SIM (3) 的任意变换，导致前一段路和后一段路重建出来的场景在自己的坐标系里面都能正常渲染，可放在一起就会明显错位。针对这个问题，传统方法往往使用耗时的优化方法，利用重叠帧的点云对应关系进行 SIM (3) 变换估计。与传统方法不同，DynStream 在训练时将每个局部场景输出的相机位姿语义从绝对位姿预测改成了相对位姿预测，输出每帧相机相对于当前块第一帧的位姿，再通过相邻视频块之间重叠的一帧关键帧，将局部场景通过相对位姿变换到全局坐标系；为消除不同局部重建场景的尺度差异，网络额外为每一个局部场景预测了一个正的尺度变换因子，将场景尺度统一映射到米制尺度，实现了无需任何额外计算的全局场景聚合。

动静分离的场景累计模块。DynStream 除了重建场景高斯基元的基本参数，还为每一个高斯预测了动态概率，根据一个固定的阈值区分出动静态高斯，静态高斯将逐步纳入全局场景，而动态高斯将保留在对应时间步，在渲染时根据时间步来选择对应的动态高斯和全局静态场景组合进行渲染。

实验结果，更高质量场景渲染与长程轨迹重建

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7686fac4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqE9VWGQicpDX0BeG9aZ1aTOvexeKQYkevvwtSS6YBmbPBzuJxHQZcWtIwMCcS2l3KHNPicxupfEibib7YEQMmsM2QCplwVGebMrP7s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 4｜五个数据集上的 PSNR 对比。

论文在 Waymo、SpatialVID 等涵盖室内外动静态场景的 5 个数据集上进行了场景渲染指标评测，与 AnySplat、MVSplat、NeoVerse 等前馈的场景重建方法进行了详细对比，结果显示，与当前前馈高斯重建 SOTA 方法相比，DynStream 在五个数据集的所有指标上均取得最优结果。

同时，进一步的定性实验表明，DynStream 在车辆边缘、路面结构、动静态物体边缘等方面的重建显著优于基线方法，同时有效抑制了动态部分的重影，整体重建与渲染质量更高。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ee74aa5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqGzoJ1X6r2BrtCFtibObbjTHRnVJ6lu6JBEh6ZIibc1dicpeDUQvbBWBqd5XuicR77W6IR4cWX9YzG7kA4ExvR5QtfALv2cTWah6mA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 5｜Waymo 场景定性对比。从上到下为参考图像（GT）、DynStream、DGGT 和 NeoVerse；每列对应同一场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6d667a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqHAk6icibD8ed7dmPFQjicM4CAgZnhxS2tWgTGMBY0DJ3H9cKjLSVGUWbeaz4Yqrcf2vLJHJqnxUw3QqbbMSkmOxrJFVa1klmiawNA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 6｜多种场景的渲染对比。从上到下为参考图像、DynStream、AnySplat、STORM 和 MVSplat

在长程相机轨迹重建方面，论文也在 KITTI 数据集总计 23201 帧、最长序列长度达 5km 的 11 个视频序列进行了评测，相较于现有 streaming 方法，DynStream 的 Sim (3) ATE 从数百米降低到了 40m ，多项指标达到最优，在长序列中相机轨迹重建能力明显更强。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7e3a73ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEzhaI8cia2m11VTkA1U11ECJCEuib5JPhGsdIzAtvG0zyOMcjxgQuULW3eibEeoWNt4owQ1plDcHDIxgPtlic5L2XibbW2Z7QqICt0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 7｜KITTI 轨迹误差。Sim (3) 对齐允许额外校正一个全局尺度，SE (3) 对齐则只校正旋转和平移，因此会保留模型自身的尺度误差。两种误差均为序列长度加权平均，单位为米，越低越好。

作者介绍

该论文的第一作者和通讯作者均来自北京大学王选计算机研究所的 VDIG (Visual Data Interpreting and Generation) 实验室，第一作者为北京大学本科生先鼎巍，通讯作者为博士生导师、智源学者王勇涛副研究员。VDIG 实验室近年来在 TPMAI、IJCV、ICCV、CVPR、NeurIPS、ICML 等顶刊顶会上有多项重量级成果发表，多次荣获国内外 CV 领域重量级竞赛的冠亚军奖项，与国内外知名科研机构和企业广泛开展合作。通视智能（VGI Labs）是该实验室团队孵化的新创科技企业，致力于探索与回答如何实现物理 AGI 终局问题。

![图片](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651068408&idx=3&sn=7a8e71ff883912554fd6ae83b786e218)

© THE END 

转载请联系本公众号获得授权

投稿或寻求报道：liyazhou@jiqizhixin.com

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=add98ca7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MzI4MjgzMw%3D%3D%26mid%3D2651068408%26idx%3D3%26sn%3D7a8e71ff883912554fd6ae83b786e218)
