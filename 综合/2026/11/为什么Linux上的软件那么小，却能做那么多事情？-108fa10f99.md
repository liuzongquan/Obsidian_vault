---
title: "为什么Linux上的软件那么小，却能做那么多事情？"
source: "dbaplus社群"
category: "综合"
score: 62
published: "2026-11-18T07:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMjYzNjkzNw==&mid=2247638505&idx=1&sn=78dd86f9b61a992b6189bcf601b0b5d8"
tags: ["Nginx", "模块化", "Linux"]
---

# 为什么Linux上的软件那么小，却能做那么多事情？

文章以Nginx为例，解释Linux软件靠只做一件事、调用系统库与模块组合实现小而强。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMjYzNjkzNw==&mid=2247638505&idx=1&sn=78dd86f9b61a992b6189bcf601b0b5d8)

## 内容

胖子 2026-11-18 07:15 广东

以下文章来源于：胖子百科

**胖子百科**

胖子百科

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6662573b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgiamgWvCHDYa5BT9G0ial7gH4htMEJB1Ol4MAyib79aibwzlj9ibWEGRuQZwLb1YsnLJ6ADIibYJJHKhcWucFI3dxNkHLBZ7cF8g5vluflgguMTF8%2F0%3Fwx_fmt%3Djpeg)

Linux最厉害的地方，是用很多小软件，拼出一个巨大系统。

网站服务器上的 Nginx，只有几 MB。

远程登录工具 OpenSSH，整套客户端与服务端加起来，还不到 10 MB。

奇怪的是，这些小软件，能干的事情却一点儿都不少。

这不免让人产生疑问：

为什么 Linux 上的软件那么小，却能做那么多事情？

今天，咱们就从 Nginx 讲起。

**一、Nginx 到底有多小？**

在 Debian 上执行：

```
apt show nginx-core
```

你会看到：

```
Installed-Size: 1306 kB
```

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a30c3efc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgiamgWvCHDYa13kLyghKZKW8pScsSzAEohmkDgkDuEXibsGByMKk4qBNJnJnUA4AjJX94px10LmK0zsxNqlH6VeN3rmLwpsRqv7IKhicNTFvSs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

也就是约 1.3 MB

这不是压缩包，而是真实占用空间。

但就是这么一个小东西，却可以做到：

* 扛高并发
* HTTPS
* 反向代理
* 负载均衡
* CDN 节点
* API 网关

全球大量网站的入口，都是 Nginx。

那它这么小，凭什么又这么强？

**二、核心哲学：只做一件事**

Linux 世界有一句非常经典的话：Do one thing, and do it well.

也就是：只做一件事，并把它做到极致。

所以 Nginx 本质上并不是：

* 一整套网站解决方案
* 一个带后台的管理系统
* 一个全家桶软件

它只是一个高性能网络处理程序。

它不关心你用什么数据库，写什么语言，后台长什么样。

它只干一件事：处理网络连接。

于是，它可以做到极致的高效。

**三、那 Nginx 为什么能这么小？**

答案是：它不重复造轮子。

它干的事情是调用系统已有能力。

比如：

* libssl→ 负责 TLS/SSL

* zlib→ 负责 gzip

* PCRE→ 负责正则

也就是说 Nginx 并不是全能选手，而是一个调度员。

这就像搭乐高：每块积木都很小，但拼起来可以很复杂。

结果就是：

* 体积更小
* 内存更低
* 更新更简单

**四、Nginx 不是“一个软件”**

可能会有人以为 Nginx = 网站服务器

但更准确一点说：Nginx 是一个事件驱动的网络框架。

它内部是模块化的：

* HTTP 模块
* SSL 模块
* Stream（TCP）模块
* Mail 模块
* HTTP/2 模块

所以它能干很多事：

| 功能 | nginx |
| --- | --- |
| 网站服务器 | ✅ |
| HTTPS | ✅ |
| TCP 转发 | ✅ |
| 负载均衡 | ✅ |
| CDN 节点 | ✅ |
| API 网关 | ✅ |

不是因为它什么都会。

而是因为它是一个可组合的框架。

**五、Linux 的真正强大：组合**

一次简单的网页访问，背后是：

```
浏览器  
↓  
DNS  
↓  
TCP/IP  
↓  
Linux 内核  
↓  
nginx  
↓  
应用程序（Python / PHP / Java）  
↓  
数据库  
↓  
文件系统
```

这里每一层都可能只是一个小软件。

但组合起来，就是整个互联网。

这就是 Linux 的魅力：

它不是一个巨大的黑盒，而是一堆可以自由拼装的零件。

所以它天然具备：

* 可定制
* 可扩展
* 可替换
* 可组合

这也是为什么 Linux 统治了服务器世界。

**六、小，不代表弱**

可能一些人会认为，软件越大 = 软件越强。

但在 Linux 世界里，恰好相反。

真正强的软件，往往都有一个特点：克制。

它们会刻意做到：

* 不做无关功能
* 不重复造轮子
* 不浪费资源
* 专注核心能力

可以看看这些名字：

* Nginx
* OpenSSH
* Redis
* HAProxy
* BusyBox

它们都不大，但它们加在一起，却构成了现代互联网的底座。

**结语**

Linux 最厉害的地方，从来不是某一个超级软件。

而是用很多小软件，拼出一个巨大系统。

所以你看到 Nginx 只有 1MB 时，不要觉得它弱。

恰恰相反——它小，是因为它足够强。

作者丨胖子

来源丨公众号：胖子百科（ID：gh\_9cbbc80e0bab）

dbaplus社群欢迎广大技术人员投稿，投稿邮箱：editor@dbaplus.cn

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=837253b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FufWcjcomw8Zf2jiaBBH3vdgfP4A2rem5YEAHYH074dc4GibhojA5B3lLZrXLDRciaVnficveaHcAUCiaIPoDsTkAduA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8e48e96c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMjYzNjkzNw%3D%3D%26mid%3D2247638505%26idx%3D1%26sn%3D78dd86f9b61a992b6189bcf601b0b5d8)
