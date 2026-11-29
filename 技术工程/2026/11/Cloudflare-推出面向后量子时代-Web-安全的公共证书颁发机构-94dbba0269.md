---
title: "Cloudflare 推出面向后量子时代 Web 安全的公共证书颁发机构"
source: "InfoQ 中文"
category: "技术工程"
score: 70
published: "2026-11-29T10:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298162&idx=3&sn=c75c55625bf15146000ae99e3718d269"
tags: ["Cloudflare", "默克尔树证书", "后量子安全"]
---

# Cloudflare 推出面向后量子时代 Web 安全的公共证书颁发机构

Cloudflare测试默克尔树证书替代传统证书链，中位性能提升9%，拟2027年初推出公共CA。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298162&idx=3&sn=c75c55625bf15146000ae99e3718d269)

## 内容

InfoQ 2026-11-29 10:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c54df46b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNjnbb2CwkxlN3fXZrzhryPSggXSugnQy3kph4ibTdB3Iia6O5L5MkIp3QjiaImbwETvBxJtdZwY5HJwHATibVGtKicCiav79CuQOZce4%2F0%3Fwx_fmt%3Djpeg)

Cloudflare 已经对默克尔树证书（MTC）进行了测试，并将其作为传统证书链的替代方案。根据 Chrome 实验报告，其中位数性能提升了 9%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Leela Kumili

译者 ｜ 平川

Cloudflare 已经 对默克尔树证书（MTC）进行了测试，并将其作为传统证书链的替代方案。根据 Chrome 实验报告，其中位数性能提升了 9%。该方法将证书数据批量打包到一个仅支持追加的默克尔树中，使客户端能够通过紧凑的包含证明来验证证书，而无需传输完整的证书链。Cloudflare 将测得的大部分性能提升归因于消除了中间证书；该实验使用的是经典签名，而非后量子签名。

基于 InfoQ 先前报道的方法，Cloudflare 详细阐述了基于地标点的验证机制以及独立透明度日志共签方，如何在大规模场景下支撑证书签发与全链路核验。

该实验针对 Cloudflare 免费套餐中的特定域名，向 50% 的 Chrome Beta 146 用户分发了数十亿个 MTC。Cloudflare 于 2026 年 8 月结束了这项实验，目前，他们正在开发一个支持 MTC 签发的公共 证书颁发机构（CA），并计划于 2027 年初将其纳入 Chrome 抗量子根存储库（具体情况取决于评估结果）。

Cloudflare 首席执行官 Matthew Prince 在 新闻稿 中表示：

> 在量子计算机具备破解能力之前完成 Web 安全体系升级，是互联网发展史上难度最高的跨主体协同挑战之一。

后量子密码学 给 Web 公钥基础设施（Web PKI）带来了可扩展性挑战。据 Cloudflare 称，后量子签名的大小可能是经典签名的大约 40 倍，这会增加带宽和存储需求。

MTC 将证书签发与透明度日志记录相结合。证书颁发机构（CA）不再逐个签署证书，而是将证书数据记录在仅支持追加的默克尔树中，并对检查点进行签名。客户端通过加密证明来验证证书是否包含在树中。

Cloudflare 使用 自动证书管理环境（ACME）协议来验证域名所有权。独立镜像共签方会验证并存储更新后的树状态，这有助于检测日志视图不一致的情况，并在原始日志不可用时保留签发记录。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99e3be7a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNgxHJbJy3jtBqxvSw231Ycj04kC0TXYZ6oibk0pYDPkMPaSEKlmT9CpnnUPllCU3YUiaxdaYaBqCHdTjJSmWHwlTyiaPemLk8MVPk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

MTC 签发与独立日志镜像（图片来源：Cloudflare 博客）

地标相对证书进一步减少了 TLS 握手数据量。Cloudflare 向客户端分发经过身份验证的地标，客户端通过加密证明来验证证书是否包含其中。服务器仍然需要证明其持有的私钥。在通常情况下，握手过程会传输一个公钥、一个签名以及一个小于 1 KB 的包含证明。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6141f0fc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNhKoV6sVB3ibE2Agmqgcofic7BTJD2Iz1wIEczQKthJOrFzf5qJoRiaxZfIN1HQSLDvKNLCqAOIiblfkQj2ib8XyB2Lw7IEceibEYI6I%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

基于预分发默克尔树地标的相对证书核验机制（图片来源：Cloudflare 博客）

客户端可能是新安装的、处于离线状态，或未安装相关地标更新。因此，服务器必须保留一个独立的 MTC 证书作为备用方案。Cloudflare 指出，要实现更广泛的部署，还有其他许多工作要做，包括独立的生产级监控、多样化的证书颁发机构（CA）和共签方生态系统，以及浏览器支持。

针对 Cloudflare 的公告，SSL.com 二级技术支持专家 Alicja Tendaj 在 LinkedIn 上就证书撤销和事件处理提出了疑问：

> 由于有效期比较短且信任根基于树形结构，旧版 OCSP 和 CRL 方案中的许多内容，如今都变成了一个问题：如何尽快停止包含某个证书。

Cloudflare 计划推出的公共 CA，将需要在通过 Chrome 抗量子根存储库（Root Store）获得 MTC 签发信任之前进行评估。该公司表示，生产环境部署将有助于确定该方案能否在互联网规模下保持透明度、互操作性和可用性。

原文链接：

<https://www.infoq.com/news/2026/11/cloudflare-merkle-certificates/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[年烧百万美元后的多Agent大撤退：为什么这位前谷歌架构师年初鼓吹裁员50%，年底却亲手拆掉AI工厂？](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298131&idx=1&sn=cf2368b9d595689d6cd483b676e6e2ea&scene=21#wechat_redirect)

[“笑死，谷歌亲自教你怎么蒸馏 Gemini”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298080&idx=1&sn=0a25a4129175ea6c6b8d2d78df8e2112&scene=21#wechat_redirect)

[这下，OpenAI 真有两个“Tibo”了！](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298014&idx=1&sn=e484112861cdf3a2393a8958233689de&scene=21#wechat_redirect)

[全球线上老系统不用再维护了，一年内全得用AI重写？一位写代码二十多年的千亿公司CEO最新判断](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297991&idx=1&sn=820c454c3c147a051e63eb11ef7d693c&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=23e01128&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

[阅读原文](https://www.infoq.cn/article/WGpi7vxi1pCiJeJBKbm7)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=bf74052e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298162%26idx%3D3%26sn%3Dc75c55625bf15146000ae99e3718d269)
