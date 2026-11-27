---
title: "Loop的风又吹到了世界模型，清华Loop4D炸场"
source: "PaperAgent"
category: "综合"
score: 82
published: "2026-11-27T11:55:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514006&idx=2&sn=8dd143481eb536a6d13a00ab0f011472"
tags: ["Loop4D", "4D VAE", "世界模型"]
---

# Loop的风又吹到了世界模型，清华Loop4D炸场

清华、浙大提出 Loop4D，用双流循环扩散 Transformer 与4D VAE 同时预测未来 RGB 视频与点云，真实场景深度 δ1 达99.99%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514006&idx=2&sn=8dd143481eb536a6d13a00ab0f011472)

## 内容

PaperAgent 2026-11-27 11:55 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fa96d56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC7EAlic2libwe4ENozcT3RunY5pP21b5UPQ6ByxEqwofCSzZia7FpotpmwzkGmxiaTKcMU8vRXribu2WEps9k7nmonWeibYeIkgb1HA%2F0%3Fwx_fmt%3Djpeg)

世界模型正在从会生成视频，走向能理解空间、预测操作结果。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5f3dc28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBibeCOnGMHtrzZohYkB13nQGwlSoP4UeJEVdsPsbTUOWMuCibWoD8qwicYiarNJ2RAX273UzNIbKJtq8UlL3SZ3LtWUwaic5AJu1yU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**清华、浙大Loop4D**盯上的正是机器人操作：用4D表示守住空间，用受控**Loop**换取质量，再把生成结果接到操作闭环，提出了核心的**双流循环扩散Transformer**技术。

![Loop4D从高保真4D表示出发，完成RGB、深度与点云预测](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe38dd3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB1AJctZ90ZqsLz0wFsrW3pGC3S2eqBUmxmK0IbfNibwy9swqJt5fYT95jVwF8gdW0VKwBNn1icjicmx5kn3eXpjcJwNvBlGPfkIY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Loop4D从高保真4D表示出发，完成RGB、深度与点云预测

输入一张RGB-D图像和文本指令，模型同时预测未来的**RGB视频与XYZ点图**。前者描述外观，后者保留三维几何，两者合起来，才是面向具身交互的4D未来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b2f0564&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwApMpkBicwwW6O22IZaLzkRg1W60aIVEpIGHy0KzvbDUxXuJt2nsXJLr4icFOqicy5Xo8phNjHDbDVm996EKEYy3syxuXicEVt4Kuk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Loop4D拆成两步：**先把4D信息压好，再让生成模型反复精炼。**

## 4D VAE：先保住运动与几何

RGB VAE加入两类监督。

* **预测式重建**：编码器只看已观测帧，未来潜变量补零，解码器既要重建，也要预测未来。
* **几何引导监督**：利用深度与相机参数跨视角对齐，在共同可见的机器人区域计算误差，专门约束运动中的机械臂。

几何VAE则从训练好的RGB VAE初始化，**冻结主编码器和解码器，只训练轻量残差适配器**。这样既学习XYZ，又尽量保留预训练视觉先验。

![图2 4D VAE训练设计](https://wechat2rss.bestblogs.dev/img-proxy/?k=b40c3a89&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB8SM7woIheBW2eydVz8bPj8J79icv3ib59qwNLsXz6hRvdyyBhyqxPRCHJ6IDn46gBnibS3R1dCqnNIFYCRicGhJYghk5ryDHWZUk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2 4D VAE训练设计

结果上，Loop4D在仿真和真实任务中取得最佳SSIM、PSNR与深度AbsRel；真实场景δ1达到\*\*99.99%\*\*。不过，它的rFVD并非最优，说明重建评价仍需分指标看。

![表1 VAE重建定量结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=e67232ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwABvqTUmzjBP5icps8bUgmdOkALmUNxEY4KvNySk1ViaiaI7FpficcxRtVr7KmQ0JA24k5h2ta6wDibVhTfefsVbTj1tjdlEaR5pm8Y%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表1 VAE重建定量结果

## LoopDiT：不是重复，而是受控精炼

Loop4D的第二个核心，是双流循环扩散Transformer。

它在**一次去噪调用内部**重复共享的中间Transformer块。有效深度增加了，主干参数却不随循环数复制。

* **双流交互**：RGB与XYZ保留各自状态、共享权重，RGB特征逐块注入几何流。
* **逐轮监督**：每一轮都接受预测损失，避免只训练最后一轮。
* **机器人区域非退化约束**：若下一轮误差变大，就施加惩罚。
* **自适应模态门控**：RGB和XYZ分别决定接受多少更新，而不是同步硬改。

![图3 双流循环扩散Transformer](https://wechat2rss.bestblogs.dev/img-proxy/?k=9808d1f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA676fRNpcict8yKrRV0kMiaOPjbuqSHCE1GjGbqAn1KDhdrXB7utYk1ybzXibIkQ64XnKSxGrTY9kUstJETab9rleXprtbUydKWA%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3 双流循环扩散Transformer

# **四、1.3B模型，开始越级挑战**

在Robot4DGen仿真任务上，Loop4D-1.3B的gFVD与gFID分别为**449.33和49.37**，优于14B Wan2.1的574.92和55.36，也优于22B LTX-2.3的502.82和60.46。

扩大到5B后，仿真gFID进一步降至**41.96**，真实任务gFID为**41.63**；两类场景的几何AbsRel也均为表中最优。

![表2 4D视频生成主结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=28b20759&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBzs36ic37b6roN9P9MtTV6IeaF0KfVQQtYmGxmDgd1yLqDt9Bb7pW8wFRnhYavicY1JIGjQFoIO7KM3zSVVx82OZIgEXAO9icSD8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表2 4D视频生成主结果

生成结果不仅给出颜色，还同步给出随动作变化的深度，为后续轨迹恢复与控制提供几何依据。

![图7 RGB与深度4D生成](https://wechat2rss.bestblogs.dev/img-proxy/?k=307ec475&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwB0h64JtWp3ls64BL4Xyb5KAwTTaLwsk7zuZSwbgEdGIxMk9IbBRrurh0jXcI7bnn35tjDEk46lN9I2w3Jkt9Sbr65G1qcWkLI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图7 RGB与深度4D生成

## Loop不是越多越好

最有价值的结论之一，是**有效深度增加，不保证质量持续提升**。

![图8 LoopDiT消融分析](https://wechat2rss.bestblogs.dev/img-proxy/?k=0108209a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDWyYzHchMBBDlzEMG8AJs68ej7ia21QTdQeVhZu8QicPOQFEXxScOMp9yDDzSldKPDllAvWDa5AZ8jqfv2Lsd3I9aPLxuEEJRRQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图8 LoopDiT消融分析

* Loop4D在**两次循环**时表现最好，继续增加没有稳定收益。
* 直接朴素循环往往越循环越差，说明约束与门控不可缺。
* 循环中间层优于循环全部层，位置比单纯增加层数更重要。
* 在相近计算预算下，内部循环优于单纯增加去噪步数。

代价也要看清：5B模型加入循环后，gFVD从618.032降至511.161，δ1从92.74%升至95.61%；但训练FLOPs从111.59升至184.96 TFLOPs，50步推理延迟从21.84秒升至29.40秒。

**它省的是参数，不是计算。**

![表6 Loop计算与机制消融](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6367bd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDPOD7qkBcks6ojX8cV9jlLkDPwSOjpOKhdMvxTOhzzRZ5cZq87fNsPicjDOo6OzN4kuCCvS8z504ZbxBbPr2M6IZQcPcJvlFQw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表6 Loop计算与机制消融

```
Loop4D: Embodied World Modeling with 4D VAEs and Looped Diffusion Transformers  
arXiv：2611.34199
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b6fef725&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514006%26idx%3D2%26sn%3D8dd143481eb536a6d13a00ab0f011472)
