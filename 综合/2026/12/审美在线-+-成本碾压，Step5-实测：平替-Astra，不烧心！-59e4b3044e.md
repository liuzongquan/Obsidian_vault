---
title: "审美在线 + 成本碾压，Step5 实测：平替 Astra，不烧心！"
source: "硅星人Pro"
category: "综合"
score: 82
published: "2026-12-02T12:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636078&idx=1&sn=f4036eb7e0a9ef1a386b7c31bdbb259d"
tags: ["Step 5", "阶跃", "AA 40分"]
---

# 审美在线 + 成本碾压，Step5 实测：平替 Astra，不烧心！

阶跃发布Step 5稀疏MoE模型，AA综合得分40，FrontierCode正确率翻倍，输出价约Astra的1/15。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636078&idx=1&sn=f4036eb7e0a9ef1a386b7c31bdbb259d)

## 内容

原创 Yoky 2026-12-02 12:13 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a9b9e922&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatT3LhKvx2WicZusIwSJkofxDacN4oDruDeiaMoLKeWk0ZbZPpuo49Lv93QRv6uLvib5bMS2DAwfExLic078nvo10yWAhAgTlSclIAA%2F0%3Fwx_fmt%3Djpeg)

阶跃旗舰 Step 5 正式发布！AA 跑到 40 分，输出单价约是 Astra 的 1/15

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9bc60ab2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatRj6GNHLvYtABbUY9GIQpE405P5mxq88FF5QEUFtIbBiakjmOrxwuYsx3I9N5JL5AWAjwLzMv05fdkBpibs4QR7Pqcf6QYgYkdwQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者*｜*Yoky

最近几天在X上刷屏、大家疯狂把玩的神秘匿名模型HungerG，终于揭底了！

阶跃新一代旗舰Step 5，12月1日正式上线。之前在Qoder、OpenCode上火爆内测的HungerG，就是Step 5的早期测试版本。

Step 5延续预览版的稀疏MoE架构，总参数6000亿，单个token推理只激活约270亿参数，支持百万token上下文窗口，支持多模态。做网页开发很顺手，需求文档、截图参考、历史代码一股脑丢进去都能处理。

在Artificial Analysis综合智能榜单上，Preview版本只有29分，Step 5直接冲到40分。这个榜单考得很硬核：写代码、操作终端、读长资料、处理办公文件全都覆盖。单看代码赛道，它在FrontierCode-AA 2.0上从11.6%暴涨至25.1%，正确率直接翻倍；更妙的是，每题平均生成token反而少了44%。答对得更多，废话更少。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=566fde58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpIAib0NWgvCAiaDrxYmFmoQO0BONU3eO4LYs8HJdibflG9GQHUBYUdvXGSfDZ6fZ2QR0YyxBZ6b71ZvUzbicSC4BicetAjQRCwDXU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

有意思的来了：分数狂飙，成本反而砍下去了。

按这套评测的加权口径，Step 5单题输出约5.3万token，相比Preview直接减少53%，单题API开销下降36%。模型单价没变，靠更高的推理效率省下大量token，账单直接瘦身。

简单算一笔账：同样跑100万输出token，Step 5只要2.7美元；GPT‑6.2 Astra标准费率是40美元，输出成本差不多只有它的十五分之一。

纸面跑分和成本优势足够亮眼，但复杂项目开发、多轮迭代、看图改代码这些开发者最关心的场景，真实表现的到底如何？

1

**实测：Token 效率拉满，Astra平替？**

最近3D建模+PPT一站式产出这个场景特别火，很多开发者都在好奇，大模型能不能一条龙搞定产品可视化，不用来回切换一堆工具。

我们试了诺基亚 7200 的互动产品展示页。页面主标题写着「Nostalgia, unfolded.」，画面右侧，一台黑色翻盖手机静静摆在白色圆台上，没有参数刷屏，留出大片空间给这台复古机子本身，整套页面、交互模型都是 Step5 直接生成直出。

复古审美拿捏得很到位。拖动旋转，就能看清机身厚度、铰链结构，转到背面，还能看见那块带时间显示的小外屏。支持放大细看，也能直接操控翻盖，沿着铰链开合。标题里的 unfolded，刚好对应这个掀开盖子的动作 ： 提起翻盖手机，大家第一反应本来就是翻开它，这个巧思一下就接上了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=71bb39d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatTufibbxRM2UR862fZ5pWLqhJqZCj64M33nQw1zcm3icdd6b6zFjC9W5Oiapyao86V1cNMkEVd0j6ian6O1caOus6JwoRbtXtEva70%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

右上角藏着「Object notes」入口。点开之后主画面的手机自动虚化，侧边滑出一张黑底信息卡片，型号、外观、规格整齐罗列。页面思路分得很清楚：先上手把玩、直观感受机子本身，想深挖细节，再点开档案查阅。

最近 X 上已经有人用阶跃模型做出了《小王子》3D 立体书，我们索性也安排 Step 5 挑战同款玩法：做一本《彼得・潘》交互式纸艺立体书，最终输出单文件 HTML，双击直接打开体验。我们最核心的期待，就是翻页瞬间的效果 —，窗框、屋顶、帆船能不能像真实纸雕那样，从书页里弹起来立住。

翻开书页，第一章就是伦敦夜景。左侧弹出一扇窗户，右侧层层错落的屋顶，彼得潘和伙伴两个小小的剪影，正在月色下飞翔。点击左下角「侧看纸雕」，整本立体书会旋转视角，能清晰看到支撑造型的纸支架，还有窗框落在纸面上的阴影。这个视角一换，质感一下子就出来了，书页厚度、屋顶之间的镂空空隙全都看得见，纸艺的真实感很足。

继续往后翻，场景切换到梦幻岛：海面之上灯塔矗立，林木山峦一层叠一层，层次感拉满。再翻一页，登场的是胡克船长的大船，右页立起两面纸帆，左边水面还悄悄露出鳄鱼的一截脊背。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82edc782&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatQEx4vTI8DpUJ0OwcHSdDk6KYrYPpGEpw05qXEvY3swJ4vF3E9XBQjWB7cIquQZJYRnPHPvcHtCq7YFG4GMZaxYIM9n7Yvf7qc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

人物画风偏简约，彼得・潘和温迪更像是干净的剪影。连着翻页体验下来，翻页弹出的动效流畅，原汁原味的折纸立体书氛围稳稳拿捏住了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=957c31d8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatTYGiaJEjs2Z7jJds7k7p62KQ288iblbsW1gfYpapibE4n0jkj7bY4yLZtKEsa7yeYJGL8tcCDGIZkAHalpYjVewFpgHbgjc9gQpA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整体看下来，Step 5 交出的表现很不错，折纸纸雕的层次感、翻页弹出的交互动效都落地到位，把童话里的经典场景变成了可以亲手翻阅把玩的 3D 立体绘本。

两套场景跑下来，成品效果和审美都在线，我们同时拉取了会话的token消耗算账：「拾音一号」整套产品PPT与交互演示仅约1.94元，《彼得·潘》交互式立体书也只要2.1元。效果到位，实际消耗量很低，而且这还是经过多轮迭代后的结果，最终呈现的效果能够和低思考版Astra打平，堪称Astra平替了！

1

**Step 5 怎么把账单打下来的？**

开发者 Ivan Fioravanti 在 X 上晒出了他用 Step 5 做的海底交互场景：里面有自主游动的海龟，前后大概五分钟，直接产出了一份可运行的 HTML。

让人眼前一亮的不只是速度。按阶跃公开的API价格粗略估算，这个3D场景跑下来成本仅约0.4美元。为啥能这么便宜？这次最终输出只有2.36万token，全程处理总token量接近93.5万，但其中63.5万命中缓存：差不多三分之二都是模型已经读过的上下文，重读只按常规输入价的十分之一计费。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57457575&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQ0nYOb8iav2cdXBU35AW5ZlIzTic8YbZ0G0r0g0RpJ7q8XKFYOLxxUAcicVoibuu6sOic8N9mmemiap6HSAQEialrjK08onVmqezBeUA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我们先厘清一个关键点：Step 5 和之前Preview版本的API标价完全没变，但在 Artificial Analysis 的全套评测里，综合得分从29拉到40，整体输出token总量下降约38%。

如果按照榜单权重折算到单题维度，平均输出token直接少了53%，单题API成本下降36%。这里要区分开，整套总数据和加权单题均值统计口径不一样。也有人会疑惑：输出砍半，账单怎么只降了三分之一？道理很简单：模型输出要计费，喂进去的需求、文件、工具返回结果，同样要按输入和缓存的不同费率收钱。

不同任务里，它的成本优化幅度差别很大。Terminal-Bench 4.1 是偏向真实终端操作的硬核任务，Step 5 得分从33.8%提升至44.4%，单题输出从26万token压缩到9.6万，缩减幅度高达63%。要注意，这些token都是模型完整推理链路产生的，我们最终看到的回复，只是其中很小一部分。

![Step 5 与 Preview 的综合智能指数及加权单题输出用量。来源：阶跃星辰开放平台](https://wechat2rss.bestblogs.dev/img-proxy/?k=0def3742&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatSBqQCNYyyEeKbvbkGSNib2GjzBOsppkoxFtEklz72icF9OAvTzrKsCpR2PicIWP4V3YZuo8FtU7FF81rPe6zibs9ibVg97eUfiaBqeY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg "Step 5 与 Preview 的综合智能指数及加权单题输出用量。来源：阶跃星辰开放平台")

Step 5 与 Preview 的综合智能指数及加权单题输出用量。来源：阶跃星辰开放平台

再看代码赛道：FrontierCode-AA 2.0 正确率从11.6%涨到25.1%，单题输出减少44%；DeepSWE从62.0%提升到74.8%，输出同样少了45%；SWE-Sweep输出也缩减41%，不过分数仅从0.64%到3.88%，两代版本在这套难题上依旧吃力。

对比几组数据高下立判，DeepSWE这种“正确率上涨、token消耗同步下降”的提升，含金量明显更高。 少花一点钱跑一次，和少花钱**真正把事情闭环做完，节省成本并不是最终目标，最终完成结果才是。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df03c540&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSYDPH2A3y7f0HiawDibzhibjssVIZgv8PT5Qa6cS4ojfiaGkb2uJBmUzhpRbkEwPwS4KhXp9JyOzAbv41icDS1OvAb2yLoRkcM12CQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

文档、表格、PPT这类任务在 AA-Briefcase v1.1 上同样进步明显，Elo分从1421来到1479，单题输出减少47%。 AutomationBench-AA 测的是连续自动化操作，按任务完成度打分，得分从51.0%涨到65.5%，输出token减少35%。难度更高的科研终端任务 Terminal-Bench-Science 0.1 提升最为夸张，单次通过率从2.4%跃升至22.9%，单题输出直接砍掉59%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6cef0e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatS10DTbibLFL60mggj0a2SD7SIb26rwtc0CSicGJgNa7UxUSRgv78K3PjR2IN8gIRSX53YC9WMgT4jcr56FgoYlBXnSJy4Kjs0l8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=44d0d831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSjTNP3JKEIkfaAgWibicN7LV6NYzupWOTNXdvkaKhnhOXpgSkRU4ePpoI0fguibsjiapOiciayvOJtsiaaVv21JnNvK0ojiad5EgMqzac%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对开发者来说，**Token efficiency** 的优势，在多轮迭代场景里感知最强。它和单纯降价不是一回事：Token efficiency 指的是模型本身做到「More intelligence per token」，用更少的 token 承载更高质量的智能输出，是模型能力的提升，而不是简单调低 API 单价。

就比如调试 bug：模型读代码、改文件、跑测试，一旦测试报错，就要带着之前的上下文重试。模型每一轮少写废话、少绕弯路，省下的成本是双重的：本轮更少的输出 token，还有后续轮次不用反复携带冗余内容；上下文越干净，后续调用的开销、出错概率也会跟着降低。

哪怕单次调用只要几毛钱，如果模型改完留下一堆回归问题、还得你手动补测试，人投入的时间成本，远比 API 费用昂贵。

反过来，如果模型交付的改动可以顺利跑通测试，开发者简单核对 diff 就能直接合并，低成本才会真正转化为日常生产力，也就是「Intelligence that works in practice」。从前遇到小 bug 嫌来回拉扯麻烦，干脆自己上手改；现在完全可以先丢给模型跑一轮，腾出精力去处理更核心的工作。

一边提分、一边精简输出，在不涨价的前提下把 **Token efficiency** 拉满，最终落地为实实在在的日常生产力，这正是 Step 5 这次最有杀伤力的地方。

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636078&idx=1&sn=f4036eb7e0a9ef1a386b7c31bdbb259d)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cda3235&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatQpZNMp85ZTQyLpbDYMYyyUlU9EDYfhS0Ts4WIAdPnMIV1bhCO1DYiaicDorELLWRBH4Z0mYBmMtiaWRibS5A6VpzCmEXicRtyOSFNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=1&sn=702aef38829fece86bdbdaeb2afd0318&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=520c293b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSA8W52SW84PRpJru2I9uzZl0evejsQoP4XVud4ibicp05xMDlbKbFOK6aoPRfcuDzCwhMcqt4BIFfPaNVyS0Vbic6uxGz7n9WU2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635892&idx=2&sn=ad03e238fe7692931c2ef36e96b8194a&scene=21#wechat_redirect)

**点个**“爱心”**，再走吧****

[阅读原文](https://www.pingwest.com/a/320103)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=dab29792&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247636078%26idx%3D1%26sn%3Df4036eb7e0a9ef1a386b7c31bdbb259d)
