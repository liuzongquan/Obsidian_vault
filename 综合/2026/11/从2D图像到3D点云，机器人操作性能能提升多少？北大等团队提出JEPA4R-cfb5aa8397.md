---
title: "从2D图像到3D点云，机器人操作性能能提升多少？北大等团队提出JEPA4R"
source: "机器之心"
category: "综合"
score: 82
published: "2026-11-24T11:05:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651075852&idx=3&sn=c8d8005bb205d8b88bfb2215f9066f8b"
tags: ["JEPA4R", "点云世界模型", "机器人操作"]
---

# 从2D图像到3D点云，机器人操作性能能提升多少？北大等团队提出JEPA4R

北大等团队提出JEPA4R，以单目深度相机点云输入JEPA世界模型学习动作表征，仿真训练直接部署真机，OGBench Cube预测200步平均点误差1.1厘米内。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651075852&idx=3&sn=c8d8005bb205d8b88bfb2215f9066f8b)

## 内容

机器之心 2026-11-24 11:05 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1046672&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5L8bhP5dIqH1taqGPzR88TO6DWdYOV9UPialn5PJwTbdqXAPz5B6YSppiaf9c86XkKHiaOxZgSdicWz8Bmp4I4hjgdAsoMGiawibRPvIIhTpOB9l0%2F0%3Fwx_fmt%3Djpeg)

一个点云世界模型，让机器人学会抓取、推动和灵巧操作

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99660e22&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5L8bhP5dIqFg0WfYlyqqeepLD4C3TibGpjf6FOH7EVuKjibcnDe74qjAU9XhgHylI3WghS7ricbx1ckkNhJHaQ2AnGqG5ZmOdwHJQLl99bxYHU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

平行夹爪抓起桌上的胡萝卜，推动积木；灵巧手从固定槽位中取出瓶子和香蕉。

这些操作背后的世界模型和动作策略头，都只在仿真环境中训练，随后直接部署到真实机械臂，没有进行真机数据微调。

真机演示视频（2 倍速）

这是北京大学、UC Berkeley BAIR、布朗大学和芬兰奥卢大学研究者合作提出的 JEPA4R。这项工作将单台深度相机获取的三维点云引入 JEPA 世界模型，在表征潜空间中学习动作引起的关键场景因素变化，并通过读取这些表征的策略头完成机器人控制，在多项三维操作任务中，其策略成功率高于图像 JEPA 方法。

除了控制机器人，研究团队还把模型预测的未来表征解码成连续的三维点云，让原本隐藏在潜在空间中想象的未来场景可以被直接观察。在 OGBench Cube 仿真测试中，预测持续到 200 个环境步，平均点误差保持在 1.1 厘米以内。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6cb6c015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFhicR0sBW715zNclI7tvTOOXpP0hjvggxAcFKppKU3KoNicWgf9RQkwxXsY48K6ewCzk3MTqwMNs9qUOzAQG2k4bGXCmnsN7uwk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* 论文：<https://arxiv.org/abs/2611.19771>
* 项目：<https://aigeeksgroup.github.io/JEPA4R>
* 代码：<https://github.com/AIGeeksGroup/JEPA4R>
* 模型：<https://huggingface.co/AIGeeksGroup/JEPA4R>

机器人操作，为什么让世界模型以点云为输入？

JEPA 世界模型通过预测未来潜空间表征来学习环境动态，无需在训练时还原未来画面的每一个像素。

但对于抓取、放置等这类真实世界中的操作，物体在哪里、夹爪距离目标有多远，都是控制所需的具体几何信息。现有具身 JEPA 世界模型大多从 2D 图像获取这些信息。但图像中的空间关系与透视、纹理相互耦合，深度和尺度需要模型学习推断。而点云则直接记录可见表面的三维坐标，提供具有实际几何尺度的空间信息。

JEPA4R 使用一台固定深度相机，将深度图转换到世界坐标系，经过工作空间裁剪、背景去除和采样，得到包含 1200 个点的点云观测。每个点同时携带三维坐标和颜色。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e57ff7c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqGvqWZfAP4liaYUicXtwrKbmVXWHCPKjd5poric6IlC92Ev8qJyQTariamuEib2mUt8HCpEODWdo3HKXhxTrZSn0V9E0tuUlicmX7Tpc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图像 / 点云输入对比图

这些点云先由 PointNet 编码为潜空间的表征，再交给动作条件 Transformer，结合历史观测表征与动作来预测未来表征。研究将点云潜空间中的预测、规划和策略控制称为 4D Point Planning，其中时间构成了三维空间之外的第四个维度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=12c44954&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqHFUdVyFAg43dWQ0IiaqmZpWoL2FvuzTvgKiaUxa2jdr7kIevbJs5jddkPgjenvAHOW6eC4aduuPUdNo1bCdCibd9J6wfJmJArWvs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

JEPA4R 整体架构

为了更准确地比较 2D 图像与 3D 点云的表现，研究团队使用相同的仿真轨迹和相机视角构建配对数据，并保持两类模型的编码器参数规模基本一致。在这一设置下，团队进一步比较了不同视觉输入表征在机器人操作任务中的表现。

冻结世界模型，检验点云表征能否支持机器人操作

JEPA4R 的一项重点，是评估世界模型学到的表征能否用于训练机器人策略，以及比较 3D 点云表征与 2D 图像表征在所测试操作任务中的表现。

研究团队冻结表征编码器，在其输出上训练策略头，根据任务需要加入机器人本体状态或目标信息，输出下一步动作。OGBench Cube 和 puzzle 使用离线目标条件强化学习，MetaWorld 和 Adroit Relocate 则采用 CortexBench 的模仿学习协议。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac6ee7cc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqF5bZWASUDuaLbJrgg8aM7w2hR6U3gBMso5eCG2mH0HsJrGuicmibveagH248XnnRBnIB2KSU0hgxsXpDm2C9sibbKrLLzkib5HPBg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OGBench 测试结果

在 OGBench 的三维操作任务中，JEPA4R 在 Cube-Single、Cube-Double、Cube-Triple 和 Scene 上均优于论文比较的 2D 图像 JEPA 方法。例如，Cube-Single 的策略成功率相比第二名从 46.8% 提高到 78.4%；Scene 从 46.1% 提高到 64.8%。这些成绩来自冻结表征上的策略学习评估。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=22ec713d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEg4KfrxOM1kpzZziaAqDeZ8Nic83kKdbquoibduvlKlLbVKrv5Y9Ij8uXjCHiaTNZuh4F1U1BYIlVhVFTvoibYnagHyeFfCNia3OekU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

cortexbench 测试结果

在 CortexBench 采用的五项 MetaWorld 任务上，JEPA4R 的平均成功率达到 98.4%，高于第二名的 96.0%。在要求灵巧手抓起物体并将其移至目标位置的 Adroit Relocate 任务上，成功率达到 88.0%，相比第二名的 65.3% 提高了 22.7 个百分点。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ccf2072&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqEXDUQpRazNtFGZdKZwVyico79IwGjRcSKKgZUrxT4PlDYRKOyk3ZvL3jaibpDDjKf6FnvpOupFkzeFcfEmAib75TuBED7s77KEOg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

JEPA 系模型表征的仿真操作任务成功率

仿真环境中训练的表征，能支持真实世界机器人操控吗？

在仿真任务中取得较高成功率之后，还需要回答一个问题：换到真实机械臂和相机观测下，这些表征能否继续支持机器人完成操作？

为此，研究团队将在仿真环境中训练的 JEPA4R 世界模型和策略头，直接部署到真实的睿尔曼 RM75-B 机械臂，分别搭配平行夹爪和灵巧手，部署时未使用真机数据微调。运行过程中，单台深度相机持续提供点云，模型根据当前观测输出动作，形成闭环控制。

在真机演示中，平行夹爪完成了抓取胡萝卜、推动积木等操作；灵巧手则从固定槽位中取出了瓶子和香蕉等。这些演示展示了：在所测试的任务和机器人配置下，仿真中学到的点云表征与策略能够直接支持真实机械臂操作。

200 个环境步之后，模型想象中的三维场景还准确吗？

潜在表征可以用来预测和控制，却无法直接展示物体怎样移动。为检查世界模型的预测，研究团队为训练完成的 JEPA4R 接上了一个三维解码器。

解码器基于 PAGE-4D 构建，将每个潜在表征恢复为单帧点云。在训练解码器时，世界模型保持冻结，因此三维重建不会反过来修改世界模型已经学到的表征。

在预测实验中，模型先接收三帧历史观测，之后根据给定动作序列自回归预测，持续使用自己预测的表征向前推演。解码器则把这段预测还原为随时间变化的点云序列，展示积木被抓起、移动和放下的过程。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=957fcf24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqFK8Xckuw8ibau3IuAphgmdqrHZ2jmtcI4Yn1CVr1dXesWo2MqzRicFxbVMdqgtEGWUxdqbB1L4GhWTqoNuibicMcPWfCgtcNoicZYk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

解码点云可视化

以仿真观测点云为参照，在 64 条测试轨迹上，模型预测的点云与仿真真实观测之间的平均最近邻距离，在 200 个环境步内始终低于 1.1 厘米。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9d75e06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEsQ0hBHDv60QhWUSrgZyJ7KbqmHlRRZAm0ybUy0Ukyj5nmurku9YnvFZEQmaXWFoiaK1o8J1un7NtXereXnubsYibnq72BYf7ls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

解码点云误差曲线图

为检验模型对动作信息的依赖，研究团队还将输入替换为另一条轨迹的动作序列。结果显示，第 200 个环境步的平均双向最近邻距离从 0.89 厘米上升至 11.46 厘米，表明模型想象的未来预测与输入动作密切相关。

作者团队

团队成员来自北京大学、UC Berkeley BAIR、布朗大学及芬兰奥卢大学。

![图片](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651075852&idx=3&sn=c8d8005bb205d8b88bfb2215f9066f8b)

© THE END 

转载请联系本公众号获得授权

投稿或寻求报道：liyazhou@jiqizhixin.com

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9c13b8b4&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA3MzI4MjgzMw%3D%3D%26mid%3D2651075852%26idx%3D3%26sn%3Dc8d8005bb205d8b88bfb2215f9066f8b)
