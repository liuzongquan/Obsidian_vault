---
title: "OCP 现场，看磁悬浮技术的散热进化"
source: "AI科技评论"
category: "技术工程"
score: 70
published: "2026-10-15T21:01:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747148&idx=2&sn=d02d94a91587d8de9e6bf676cf51749f"
tags: ["美的", "磁悬浮压缩机", "数据中心散热"]
---

# OCP 现场，看磁悬浮技术的散热进化

美的在OCP 2026展示双转子异速磁悬浮压缩机，低压比区压缩效率最高提升15%、最大流量提升约70%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747148&idx=2&sn=d02d94a91587d8de9e6bf676cf51749f)

## 内容

AI科技评论 2026-10-15 21:01 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c809677&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafO6BEfKDzOxvicPn9brH288Y8oSTznLnygIIWCqpEeIowGEkXu7OfP2sXYKyE3ia3AzB462YXD3OPC0KFgcUluT5zHLPtFv6Syfc%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=421f11a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOib1L6iaias60YWlV5o1vGuxe8B35yyibBR1iapygDyib2vKQFbDtAFOO61DqibhTBHd5lEgWKTPNndYmSibC6N3L14qzI6lQ7HI2vG2A%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

美的新一代双转子异速磁悬浮给出的一次侧答案。

    编辑丨李希

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)****

在圣何塞举行的OCP 2026全球峰会上，美的同时出现在两个地方。

一处是英伟达MGX AI Factory生态展区的官方参与企业名录，美的是少见的中国名字；另一处是峰会的技术讲台，美的楼宇科技研究院院长丁云霄博士，展示了面向下一代 AI 数据中心散热需求的架构级创新。

前者是一个颇有分量的席位，后者解释了这个席位从何而来。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**01**

## ******OCP 上美的拿出了什么******

丁云霄的演讲没有从产品参数讲起，而是先讲冷却需求的变化。面向GW级AI数据中心，冷板供液温度正向45°C提高，自然冷却的应用窗口不断扩大；缺水地区又在转向不耗水的干式散热。冷机因此要同时面对两种截然不同的任务：天热时扛住高温满负荷，接近自然冷却时又要在“小温差、大流量”下高效补冷。行业沿用多年的“一根轴带两级叶轮”的设计，很难把两头都做好。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51acde1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafNG2Bq66nLSt9ProM84nxlicOfpDWznPjzMICyRCJXHo1e3iaM5pXp09Jjxv705rg6pLc0FrBIrzACd3D4WNqc2hjymXKsH9gYSs%2F640%3Fwx_fmt%3Djpeg)

美的的解法是把一根轴拆成两根。两根转子各配一台电机、独立调速，必要时还能停掉其中一级，只用一级运行。按照演讲披露的数据，与传统单轴同速方案相比，新架构在低压比区的压缩效率最高提升15%，最大流量提升约70%；在一个低压比算例中，同等冷量下压缩机功耗降幅40%。

此外，比省电更受数据中心业主关心的，是不断冷。冷机在自然冷却和机械制冷之间来回切换时，最怕冷量出现缺口。双转子架构可以先用单级快速启动，更快恢复制冷，断电后也能更快重建；切回自然冷却前，则先用单级把冷媒“预冷稳”，再平稳交接。与此同时，通过轴承、传感与电机的集成设计，压缩机的长度仍与传统单轴产品相当，装进机组不需要多占空间。

这套从冷却工况倒推压缩机结构的思路，也让美的旗下Clivet在本届大会上获得了“2026 GW-Scale Open AIDC优秀技术分享奖”。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**02**

## ******不是一次临时亮相******

把时间线拉长看，美的这一年的动作是连贯的：3月，投资超10亿元的顺德液冷智造基地动工，为磁悬浮冷源和CDU的规模化增产交付做准备；5月，面向全球发布数据中心温控整体方案；9月，在硅谷AI Infra Summit上向北美客户首次介绍双转子异速技术。更早之前，美的自研的磁悬浮补冷CDU已在东南亚一家大型云服务商的超大规模数据中心批量交付。

产能、方案、核心技术和落地项目，四件事叠在一起，才构成了这次进入名单的底气。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**03**

## ******名单之后******

需要冷静看到的是，进入生态参与企业名录不等于拿到订单。AI基础设施客户对可靠性要求近乎苛刻，从“被列入”到“被认证”，中间隔着测试、验证和可供考察的标杆项目。

丁云霄在演讲最后发出的邀请，恰好指向这一步：与行业伙伴共同建立评估方法，开展试点部署。对一项新技术来说，这比任何数字都更关键——它需要在真实的数据中心里，经历冬夏和满载、轻载的检验。

过去，中国企业在全球数据中心供应链中的位置，常常由规模和成本定义；这一次，美的是带着自研的核心部件和一套关于“冷源应该怎么设计”的完整思考，走进了全球AI基础设施的参考体系。在英伟达的名单上，美的拿到了参与资格席位，在OCP的讲台上，它交出了技术答卷。

接下来的成绩单，要由一个个真实项目来填写。

（注：文中性能数据来自美的在 OCP 社区公开的技术资料，对比基准为传统单轴同速两级磁悬浮离心压缩机；实际效果因气候、负载与系统配置而异。）

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d71e4bad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMFFCSPb1BNDBKEQiaecbtBicdI4W7jvNYic08gQTQ5GXuQB7UYd2wZLicZUUGWibrQslR5ac6DMMJNwbia5iaGF8on8tBFePIhemxqjo%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247746642&idx=1&sn=1b0dcf53c5ba3506d972a0ea72e066d7&scene=21#wechat_redirect)

[吴佳俊 IROS 2026 演讲：结构化表征不是答案， 是机器人学会推理的脚手架 | IROS 2026](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247746642&idx=1&sn=1b0dcf53c5ba3506d972a0ea72e066d7&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6bced74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOstePWOEP3EcALnIelEibACCRXyujvhGeAno66HrhhNvNOHPBu5mVAFPxefCHH197skAZicUP8KzjfnicicbcCoJVNYIHv15E61HM%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247746640&idx=1&sn=b05fcc825e9bd715df25832c6a21367f&scene=21#wechat_redirect)

[IROS 2026大奖揭晓：长期记忆拿下最佳论文，人形机器人打网球、端托盘双双获奖](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247746640&idx=1&sn=b05fcc825e9bd715df25832c6a21367f&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b13de454&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPusibW6wG0uwrGsBm5wRQGYHfGXHyoN2u91kCPSsjKxekxiaUcRXvRhulDiafoQ1QBYh7dRSvHI0UJbg%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.leiphone.com/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7984c406&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247747148%26idx%3D2%26sn%3Dd02d94a91587d8de9e6bf676cf51749f)
