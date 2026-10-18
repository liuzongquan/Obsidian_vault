---
title: "许愿式编程？实测DeepSeek 4.1 flash 1017 : 3d建模巨幅提升，但思考时间也拉长了"
source: "AI寒武纪"
category: "人工智能"
score: 83
published: "2026-10-18T00:27:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519680&idx=1&sn=1a132b36ad27c0746144822e8075369a"
tags: ["DeepSeek V4.1 Flash", "3D建模", "许愿式编程"]
---

# 许愿式编程？实测DeepSeek 4.1 flash 1017 : 3d建模巨幅提升，但思考时间也拉长了

作者用DeepSeek Harness实测V4.1-Flash-1017生成火星登陆三维模拟，单次任务耗时2.5小时、耗3900万token。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTkxMjYzOA==&mid=2247519680&idx=1&sn=1a132b36ad27c0746144822e8075369a)

## 内容

原创 心兰 2026-10-18 00:27 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cb02aedf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKqYq1Hy61qGricSFxcoGmGbUWXmXprZniaCwZtda97hhy8RIEozsDlvN1YG6ibgaFV1LmHPrUWKW3jK2DXQ8sQW7icKMMn48D8hZSY%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8bf8e278&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKpibK6BRgQzvnIA59GicrOARf5Bu5ps2tDZKyHDSiakFBPDGMpibqejFVWlTMhJO70ZggU0UbBHsoCRIDF68GI5EwcyvLvTBibUib6rw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

↑阅读之前记得关注+星标⭐️，😄，每天才能第一时间接收到更新

DeepSeek 突然更新，flash模型进化到deepseek 4.1 flash 1017，从跑分来看已经超越kimi k3和glm 5.3 ，接近opus 5

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3ea779c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKr47N5hbP0iaeulo52Geg3WDYPibKObFP04MXTANhlbVmvGC750pBKVvkwdCUv1DU39OfJoFrKg9d896ibbjJldpJibialFwICibpYvk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

跑分如下：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2f215dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkJjlNiczXgKqwM5icZunFiav5Fjx9UlGA398z0LeCkbNBkS1yZjBh26qFtico5VerSYuWTTzyJvbCjP8Y0mfqUvibg4ibVuzw8wb2nXQGNOPXsBG4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

deepswe1.1跑分尤其强悍，这个是衡量原创、长时程软件工程任务上的表现，处于帕累托前沿：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=178ed86e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkJjlNiczXgKoLXeibxcp5IzH8Ah2faBgz6P7D0Wln4ORXVJUs2vQtT58mzSOdcUSZOHq1iaqjCuia6FBicmF3ibuYF7iabPbK8RwZicicqFAtI0ica7wE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

我做了一下测试，用的是最新版deepseek harness 极简模式

提示词很简单：

用HTML和three.js制作一个火星登陆模拟过程，全程要符合物理过程，逼真，发挥你最大的想象力，开始吧

看看许愿式编程能不能一键成真

这个提示词是我一直以来的用来测试新模型的，非常考验模型一次性长时软件任务完成度

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffa78052&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKqfm0pHW2swAmP30x702Nd95kBnv5vBic8mHrPMRzHcNX835TIE1V0S67vf0OKSHbIPVUibFjs4Wc7L22IOibCKkmLrQoiakY0ib75Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我直接放结果：

任务单次用时2个半小时，花了2块钱左右，消耗3900万token

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d953823&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkJjlNiczXgKoTmnX4tnFgbAGibLhVbTicbnng02vpQbialrkic7bSVU3zdhVu2dj8IIfu7Z178Xmq5AvI2zP4gb0nktyibZ168mOnH6RwdicrpCibSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

总的来说，虽然token速度极快，全程达到了250tok/s，但是思考用时太多了，导致整个任务非常慢，3d建模能力肉眼可见强了很多，问题也有比降落伞建模出现错误，没有声音，整个任务完成度相当高，我的感觉是这个任务表现非常接近kimi k3 max（kimi k3 max 用时1个半小时）

kimi k3 max 结果大家自行对比：

模型已经同步开源：

DeepSeek-V4.1-Flash-1017 模型权重下载地址如下：

## HuggingFace:

## <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017>

## ModelScope:

## <https://modelscope.cn/models/deepseek-ai/DeepSeek-V4.1-Flash-1017>

--end--

最后记得⭐️我，每天都在更新：如果觉得文章还不错的话可以点赞转发推荐评论

/...@作者：你说的完全正确（YAR师）

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=cd92ded2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTkxMjYzOA%3D%3D%26mid%3D2247519680%26idx%3D1%26sn%3D1a132b36ad27c0746144822e8075369a)
