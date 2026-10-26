---
title: "谷歌：用了20年的Softmax竟藏了2个Bug"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-10-26T11:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513014&idx=2&sn=b58f074a6103308be4ddf866b163f5c2"
tags: ["Softmax", "数值Bug", "grokking"]
---

# 谷歌：用了20年的Softmax竟藏了2个Bug

解读Google研究：标准softmax加交叉熵实现存在精度悬崖与相消误差两个数值bug，可致grokking损失尖峰。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513014&idx=2&sn=b58f074a6103308be4ddf866b163f5c2)

## 内容

PaperAgent 2026-10-26 11:03 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=59edf2ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDXCYTmURWsyiaVHfKy6ibddFnY8fnvkqaeUW1BmfqH8pqmUXvLd3Fhczks6ha0PuVefDo2IEwRACpyX5dQUOcLEHsScoDYUO2WM%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

**softmax 加交叉熵**，大概是深度学习里最「不值得怀疑」的组件了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cff62ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCic3xPXG2ha3arziaFyr9icGUn32iaaVLl1JA7A8PD6wt4Ou9Oh9gtc0r7bgOUtrKrDZSTbeajQaCgWbfCPNgwpLWZhRcsiaaia5icBI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

所有框架——**JAX、PyTorch、TensorFlow**——的实现都遵循同一套教科书写法：先减去 logit 最大值防止溢出，再算指数归一化。这套写法 **2002年**就写进了数值分析教材。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62d73d5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCbI7a6BBKiaUoiaZDgAMdqco4rOjMy43yB8W5Z21blTuh0BH9rgu0vjF2E2HQHlgefH7vGtGs674UaHMBmHYKRwIxcy4Nib7zP8I%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

直到Google发现:**这套标准实现里藏着两个数值 bug**,而 grokking 研究中困扰大家多年的「Slingshot」损失尖峰,正是 bug 的直接后果。[英伟达：全新Agentic世界模型](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512983&idx=2&sn=c228c6123a1cf9ce0cbb50ba1f691830&scene=21#wechat_redirect)

![Figure 1:标准 softmax 与交叉熵中的两个 bug](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6524382&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAmChBdib06sYUPic3gNAh3j2NgamfuHHnw4QNSKibCHslMZseUcnDvMNEicQtImiawGzMCmCv1TJPemFEA7EgI45LeHXGKmiaQSsUpE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 1:标准 softmax 与交叉熵中的两个 bug

## 两个 bug:精度悬崖与相消误差

**第一个 bug 叫 Softmax Collapse。** 当模型对正确答案越来越自信(用 logit margin m 衡量自信程度),目标 logit 的梯度本应指数级缩小、但始终非零。可标准实现里,一旦 m 越过一道「精度悬崖」——bf16 约 5.5，fp32 约 16.6，fp64 约 36.7——这个梯度就被直接舍入成 0。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1ea0cdad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAQ6UQQJxYfqCMRjSHyTVpWzlZhQgELxC2cvd1giaAmmL8Y2T86OCJaiarHHyXL3HVuHgULrwicH1CAap2ibeQZIcpBu0MclHfR90A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**第二个 bug 叫 Softmax Cancellation,专坑蒸馏。** 学生 logits 逼近教师 logits 时,标准实现分别算出 q 和 p 再相减。两个近乎相等的概率相减,精度大打折扣;更糟的是前向用 softmax、反向用 log-softmax,公式路径不同,**即使学生与教师完全相等,梯度也不为零**,留下一层甩不掉的噪声地板。

## 修复:核心就一句话

两个 bug 的修复思路出奇朴素:

![Figure 2:Slingshot 机制,有无修复对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=725eb5ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCXtjS4mzfdFUiaiaNQBZpd9VcibVE41uGASoOrq2CjKIicUT3ibskomlyNaCu3GY9WpZOllhjk8H4dMicrZPCAoD9mJ0xnmtll1tvDQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 2:Slingshot 机制,有无修复对比

* **永远别把 1 和 e^{-m} 直接相加。** 把最大 logit 位精确置 0,用数值稳定的 softplus(−m) 替代 log(1+e^{-m}),autodiff 会自动推出「目标梯度 = 非目标梯度之和取负」,天然零和。
* **在 log 空间直接算 q − p。** 借助 expm1 和 log1p 避开一切「减 1」操作,学生等于教师时梯度精确为 0。

不修精度、不做内部 cast,几行代码的 drop-in 替换,几乎没有额外开销。

## Slingshot 的真相:一场由舍入误差引发的循环

grokking 训练中,网络先火速记忆训练集,泛化姗姗来迟,期间损失曲线上反复出现诡异尖峰——这就是 Thilak 等人 2022 年记录的 Slingshot 现象。本文给出了一条完整的因果链:

![Figure 3:归一化 Adam 步长随 margin 的变化](https://wechat2rss.bestblogs.dev/img-proxy/?k=b4465120&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwACNLNyLlAfaMQhhxsTLGbFa7Ev6ZtYXMxicdpS8TzPrDrZszEoXda1tFicTZYuMZC1pXmuGhpJskt7UMkQ9WDtdGl3icNFv8MkuM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 3:归一化 Adam 步长随 margin 的变化

margin 涨过精度悬崖 → 目标梯度被清零 → 参数梯度近乎消失 → **Adam 的二阶矩 √v̂ 指数衰减** → 权重衰减把个别样本拖回悬崖之下 → 目标梯度突然恢复,而 Adam 此时要除以一个极小的 √v̂+ϵ → 一步巨大的参数更新 → 损失尖峰 → 周而复始。

修复后的交叉熵让梯度平滑穿过悬崖,尖峰彻底消失。上图两组实验很说明问题:有权重衰减时,修复版 5 个种子全部 grok 成功(**100±0%**,标准版 94±5%);无权重衰减时,标准版在约 1250 步撞崖,测试准确率从 61% 崩到 23%,修复版则平稳走到 \*\*85%\*\*。

## 一个漂亮的副产品:m\* ≈ log(1/ϵ)

修复后还有一个耐人寻味的现象:margin 不再无限增长,而是停在 18.4 附近。这不是精度限制,而是**权重衰减与 Adam 归一化步长的平衡点**。当梯度 |g| 缩到远小于 ϵ 后,Adam 的归一化步长随 e^{-m} 衰减,与权重衰减 λθ 抵消时训练自锁,解出来就是 \**m* ≈ log(1/ϵ)\*\*。

![Figure 4:不同 ϵ 下 margin 平衡点的验证](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b65dd2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAeNIfyT2E22DJ3Pib2z8MYiavNZZeEqecicIhoCrqshqYPjcTEITElITuqIUrLvfFZpootKoCFqib1UsKMDgeCLgmtH1kMFCFFOHU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 4:不同 ϵ 下 margin 平衡点的验证

这个公式顺手解释了为什么默认配置必然中招:ϵ=10^{-8} 时平衡点在 18.4,恰好比 fp32 悬崖 16.6 高一点点——**标准实现总是在到达平衡之前先撞崖**。

![Figure 5:三种浮点精度下的对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f51142c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAnDCxJJU4IxuRIA4fxEvGa8eF42kEavWx1en6omdBbDZickqpY5S0wmcrha1bvIAgBP1VkczbtQlhFZ0RiaKIn8YKMiaKtMDXWxY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 5:三种浮点精度下的对比

作者用 LaProp 在 fp32 下验证了跨越多个数量级的 ϵ,实测平衡点与解析预测逐一吻合;ϵ=0 时 margin 则一路涨到梯度本身下溢(m≈81)才停。

## 实验:修复版全精度通关

在 a+b mod 31 的 grokking 基准上,标准实现一路撞墙:bf16 在 m≈5.5 就停滞,fp32 在 16.6 反复尖峰;把 ϵ 降到 10^{-16} 后,连 fp64 都在自己的悬崖 36.7 处翻车。修复版则在**三种精度下全部平滑收敛到 100% 测试准确率**。

![Table 1:各损失函数在模加法上的对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=d198ecab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBibP2GEY6icrLNxAbUEv1M5PjQAqDI5zvTepFlRbRysCMn0NTatWXa1vvbMQKP02AOdgg7mPrufcH95KyXqlIVIf0K5Icna1LnE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Table 1:各损失函数在模加法上的对比

与两种近期改进方法相比,差距同样明显:Zero-sum Proj. 只给目标 logit 补回 −1/K 的梯度,margin 卡在 18 附近,ϵ≤10^{-12} 时准确率**跌破 50%**;StableMax 改用线性增长的替代函数,margin 失控膨胀到 **10³–10⁴**,准确率全面落后。

![Figure 6:四个 grokking 任务上的结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=5fc40bb5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAYhGq46dMuuyUsC9P5lwhUL9oRGa2yD0shyGo40V8rAm8lYQpD9UDfkHEzYIvibBteETVJIjX688kONNiaXaXKXYUjln9Mt49vw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 6:四个 grokking 任务上的结果

泛化性也站得住:文献中四个不同的 grokking 任务上,fp32 修复版的表现**追平 fp64 标准版**,而 fp32 标准版无一例外在悬崖处崩坏。

![Figure 7:学生以教师权重初始化的蒸馏实验](https://wechat2rss.bestblogs.dev/img-proxy/?k=6baa1408&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBsypicnKcNtiaHXdB8rvX6WbFHXgY2D3fuFJHjicvAia5HSUUTxXkm4C6riatoJjoERjiafgic1SkwvJmmsWX6o7MaHupk6TibG8icnoA4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Figure 7:学生以教师权重初始化的蒸馏实验

```
A Fix for Softmax and Cross-Entropy  
https://arxiv.org/abs/2610.31642
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8c2231dd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513014%26idx%3D2%26sn%3Db58f074a6103308be4ddf866b163f5c2)
