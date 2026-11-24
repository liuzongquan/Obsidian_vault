---
title: "不用换手机，旧款 iPhone 也能「解锁」充电上限"
source: "少数派"
category: "综合"
score: 64
published: "2026-11-24T12:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247640738&idx=1&sn=c5f886511601654df0db8aed824225cc"
tags: ["充电上限", "智能插座", "快捷指令"]
---

# 不用换手机，旧款 iPhone 也能「解锁」充电上限

教程用米家智能插座配合快捷指令，为旧款 iPhone/iPad 实现 80% 充电上限。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247640738&idx=1&sn=c5f886511601654df0db8aed824225cc)

## 内容

原创 化学心情下2 2026-11-24 12:00 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62f34e06&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11muo8QndNQeGIWFglI4roWUJFKicHpibyklt6PG59jzqhVgLtbDu5crphzbSiaYoHuQzIHzONHDOJLgQTORankge1CSicib0rRSoiaWlU%2F0%3Fwx_fmt%3Djpeg)

不用换机器，简单配置守住你的电池寿命

近几年越来越多的数码厂商都开始在自家系统中加入「充电限制」功能。比如 Apple 从 iOS 18 开始，就为 iPhone 15 及后续机型带来了更细致的充电上限设置：在「设置 - 电池 - 充电」中，用户可以按 5% 为一档，把充电上限自由限制在 80% 到 100% 之间。对于常年插电使用的朋友来说，把充电上限卡在 80%，理论上的确能有效减缓电池衰减速度、减少循环次数。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32233663&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11mvuwDH6VDqTnfqnwV2nwkcAayanSkuicJAsRAWNTjWc5f1SzJQuazvYOcMWIhQBU0Fnln89oiaM5LK3IMuUcxF6Uia7ku9b8JxicQg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

但遗憾的是，这项功能目前有相当严苛的硬件门槛。Apple 明确限制只有较新的机型才支持，例如 iPhone 15 及更新机型，搭载 M2 及以上芯片的 iPad Air、搭载 M4 及以上芯片的 iPad Pro、搭载 A17 Pro 及后续芯片的 iPad mini 等。

我自己手头长期开启充电上限的设备，使用一两年下来电池健康度依然能保持在 95% 以上，保护效果非常明显。这就让人难免琢磨：对于家里那些不在支持列表里的旧款 iPhone 或旧款 iPad，有没有办法也能用上类似的「充电上限」功能呢？

在实际折腾了一番后，我发现想在旧款 iPad 上实现实现充电限制，远比在旧款 Mac 上复杂。Mac 可以依靠相对开放的底层 API，通过像 AlDente 这类第三方工具直接控制充放电；而 iOS /iPadOS 系统沙盒严格，第三方 App 根本无权干预底层的电源管理芯片。市面上的常规充电器也只是按快充协议电压，来猜测设备的电量、并在 80% 时自行切断。

所以，最后发现还是从供电端动手改造最方便。我可以利用米家智能插座，配合 iOS 自带的「快捷指令」自动化：当设备充到 80% 时让设备主动呼叫插座断电；电量自然消耗后再重新通电。

这样一来，就能曲线救国，旧设备也有了「充电上限」功能。

▍前期准备

这套方案的改造成本非常低，前期只需要准备三样东西：

* **智能插座一个：目前各电商平台上支持接入米家、Apple Home、或是其他可以远程通断电的普通智能插座即可，米家的价格一般在三四十元左右，所以本文将以米家为例；**
* **设备端软件：在需要控制充电的旧款 iPhone 或 iPad 上，安装好对应的 App，以及系统自带的「快捷指令」App；**
* **基础配网：先将智能插座插上电源，并在对应的 App 中完成绑定配网，确保能通过手机正常控制插座开关。**

▍设置自动化

在米家 App 中创建控制场景

首先我们需要在米家 App 里创建两个最基础的控制动作：一个负责断电，一个负责通电。

创建场景

在 iPhone 或 iPad 上打开米家 App，切换到底部的「智能」标签页，点击右上角「+」新建智能：

* 触发条件选择「手动控制」；
* 在「执行动作」中依次选择「家居设备」- 找到你的「智能插座」- 选择「关电源」；
* 将这个场景重命名为「关闭 iPad 充电」，确认无误后点击「保存」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a85991d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11mv65gnRdaRxBYibW6ummypPpxCA8h2icelOT2IPuOLfOtLUJJ9LIvdt8KgmXicHBibfHFPCUXu4fLHP7ucBM4Ydia6DmqHUwnf27BSs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

创建完成后，建议先手动测试一下：在「智能」页面的手动控制列表中找到「关闭 iPad 充电」，点击卡片右下角的三角运行按钮。

按照同样的逻辑，我们**再创建一个重新通电的场景，命名为「开启 iPad 充电」**，点击保存。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b7a7c8a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11msdoQNHlUiavxaZ0uZkgxLvx5j4p111zWXyyzV4AeadNkibIAYj1iak93AG6bd6Xfx7sUOzNUCtXf0ibyibicJUVs6kMEvwkUZe6ic0nM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

将场景添加到 Siri 捷径

接下来要把场景同步给 Siri，这样 Apple 的「快捷指令」才能调用米家的执行动作。

在米家「智能」页面的手动控制区域，找到并点击「添加到 Siri」按钮。在弹出的列表中，分别找到刚才创建的「关闭 iPad 充电」和「开启 iPad 充电」，点击「添加到 Siri」。添加完毕后，这两个场景就会自动作为独立动作注册到 iOS 里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c760d22b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11munCDKRZHmp65FC2RsGMth4JhPdGc8SlbEuYfZicqQfWQU50oGZXxOcEL6bqWpiahzg3lFSLvwNRFYhQO28DXcT1kX0FYibB6WbPI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在「快捷指令」中配置自动化规则

设置「充电到 80% 自动断电」规则

接下来就是要设置「快捷指令」里的自动化了。我在之前的测试里，我发现 iPhone 或 iPad 锁屏休眠后，Wi-Fi 可能会自动断开省电。如果这时候正好触发自动化，就容易因为没连上网导致断电指令发送失败。所以在快捷指令里，我们还要先加上「打开无线局域网」并等上 5 秒连网。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27c80903&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11muW3NxVSG7QicX99wVBRNstVvkopn2o9wknbbjp6NRuDaMceUp3kh2SyibEWYI3orvgwkLJECjYS1TSYiaQbGJyyMfN1iboic0DLic5A%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

打开「快捷指令」App，切换到「自动化」标签页，点击右上角的「+」新建个人自动化：

* **设置触发条件：选择「电池电量」，设置为「高于 79%」，并选择「立即运行」，关闭「运行前询问」；**
* **唤醒网络：添加操作，搜索并添加「设定无线局域网」，设置为「打开」；**
* **等待就绪：搜索并添加「等待」，时长设置为 5 秒，留出设备重连 Wi-Fi 的时间；**
* **执行断电：添加「运行快捷指令」，选择之前添加到 Siri 的「关闭 iPad 充电」；**
* **额外保险：但米家自动化需要依靠公网转发，所以为了防止公网网络波动导致自动化失败，可以在后面再加一个「等待 15 秒」，然后再次添加「运行快捷指令：关闭 iPad 充电」，作为额外保险。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f4b3edc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11msvxZicEmkAIicibmGQks39aeWIQQYGWuQqzO6hia7hGKgNh0EWZjptibACBasEqrThunadllxnibVpwVCxBaxpFZnTpogIiaeJed2e2k%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2be20c2a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11mvTfCn0JVIVPEia1u27nYKPboibMHFVc450TVLcjRfgiccMZ7dupcDbVJ7R0JY7PaAkv8KExmKxe7R4kjnTXjyaME4KVuTba42NpE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

设置好之后，可以打开「运行时通知」，方便锁屏的时候检查状态。还记得要点开详细信息，确认一下允许「锁定时运行」。**首次保存后，记得手动点运行一次，**允许快捷指令调用米家的权限，避免后台执行时卡在授权弹窗上。

**设置「掉电到 75% 自动打开智能插座待命」规则**

光会断电还不行。要是插座关了就一直不管，设备放着自然耗电后就没法充电了，所以还要加一条规则：电量掉到 75% 以下时，重新打开插座。

这里之所以设为 75% 而不是 79%，是为了留出 5% 的缓冲。如果电量一掉到 79% 插座就开、充到 80% 又马上关，我担心插座容易坏。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0010af7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11mtAVickqByjPNDQHBicYG6Fus6ID2pbPZfYnf1uIvLyrKCmYX7AsTbcibPy4aDEWMSQO2lO7VDmcE86HANaVWVCfj4pnOjJkRk6ho%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

配置方法跟上面类似：新建自动化，同样选「立即运行」：

* **触发条件：选「电池电量」，设为「低于 75%」；**
* **打开 Wi-Fi 并等待：先「设定无线局域网：打开」，再添加「等待 5 秒」；**
* **执行开电：添加「运行快捷指令」，选「开启 iPad 充电」；**
* **额外保险：同样加上「等待 15 秒」，再执行一次「开启 iPad 充电」。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c8624a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11ms9elydPIAIZKd8bVEGHYKAl0pHye3XeLJoib9fYlrpWrnGcjsJTWkZ31BK6U7sDPTQlHmUAbfFFVbE6VjOVibiaZLtNxzvMMmOWQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d71851c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11mvzAnWGQsXUSeJOyxXDRWbN73j3ozgkSwWM0Ow7icPN9CibubWOxV9qDDmvJpW345oBDiaguxRxM3Lwav9rfYg4XoTk7MSicY2UfeY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

同样确认好权限，手动测试运行一次完成授权。

当设备电量高于 80% 时插入充电器自动断电

有了上面两条，平时基本就够用了，但我还经常会把 iPad 带出门用，所以如果已经在别的地方充到了 85% 甚至更高，拿回家插上这个插座，因为电量没有经历「从 79% 涨到 80%」的变化，就不会触发刚才的第一条断电的自动化；要是插座刚好开着，就会一直充到 100%。

所以要额外设置一个规则：**检查当前电量，超过 80% 就直接断电。**

* **触发条件：新建自动化，选择「充电器」-「已连接」，勾选「立即运行」；**
* **读取当前电量：搜索并添加「获取电池电量」；**
* **添加判断规则：添加「如果」条件，设置为「电池电量」「大于 79」，用不到的「否则」直接删掉就行；**
* **执行断电动作：把之前的断电操作塞到「如果」和「结束如果」中间，也就是先打开 Wi-Fi、等待 5 秒，再运行「关闭 iPad 充电」；**
* **额外保险：同样加上「等待 15 秒」，再执行一次「关闭 iPad 充电」。**

同样确认好权限，手动测试运行一次完成授权。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f007fc57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11mvdCvagbC13zVFf9HWZqkfPv4f7CvB8tH3KB3sCDDwaNFCHx8vzIc146AUWeQplYoJZTRbEG6vtxQquEtc1InJ9hby0SMvMYmU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9824221d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFZqFDEQ11mvPGDINSNsAjFzAOkrc12FZianPalvWBFEe7zS1fxWRiapStJuhu2kKXQZ1goE2K2jnY8Qa0tPJZ78pVua6bcN4NN2ibWKvv3gcDM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

临时给 iPad 充满电

自动化配好后平时完全不用管，但难免遇到第二天要出远门、或者想临时充满 100% 的时候。不过这种临时充电的场景，要打开米家 App 关闭自动化开关还是太麻烦了点，结束了还得记得重新打开自动化，真的要靠快捷指令设置自动化又太复杂了一些。

所以，这种临时情况不如就换个插座给 iPad 充电最合适。

▍最后

搞定这套设置后，老设备的充电限制就算搭好了。虽然比起 iPadOS 系统内置的「充电限制」要额外多个智能插座，但三四十块钱还是要比换 iPad 便宜得多，也不用担心长期接电，导致的电池鼓包或者老化了。

---

原文链接：

<https://sspai.com/post/118705>?utm\_source=wechat&utm\_medium=social

作者：化学心情下2

******/****更多热门文章****/******

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef85c0c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFZqFDEQ11mtibEcX98XFJZ5YQbXiamT1iaJl5vzs7Cdov8gHSTwpPPwzRIOTKuuLOFMPbluSsJicTthLONVzG3Yo7u3Agb2563Jd9icWG7eEYsH0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247640465&idx=1&sn=90f2909a5138de5739c43588e9c5a72d&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=36586588&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFZqFDEQ11msKs4cX6kRGEfY5brriaAdxXNMMiaiaLcTLL9nFTu5sSialVyLHGia1AWcEibWqtaPybKJ7ibPRszKbu4GuGhlfgKQYNtkcDscaTJKolw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247640466&idx=1&sn=ee3956e0ef77eada2ac6674a21da495f&scene=21#wechat_redirect)

******/****产品推荐****/******

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1db29e3c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFZqFDEQ11mujRjJicUn1mhImFNWn4UQaJSoYImo3gCFmicxm86DuKsF9yajeLvNGuBQzAIU5fIApOSIjScMj2zDGsZhFVmm5UEyCeMjf22wpI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08fce703&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FFZqFDEQ11mtVKGaAlbkuW0icPat1k6o07zWhzWreopgzq9hjedOAicFW95XLUqeqn45aqd7ictiaJe99xIgcFTnuf7ibGiaRSG4fMOxicLEgE34D9Y%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

[阅读原文](https://sspai.com/post/118705?utm_source=wechat%5cx26amp;utm_medium=social)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=58d2e6c9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU4Mjg3MDAyMQ%3D%3D%26mid%3D2247640738%26idx%3D1%26sn%3Dc5f886511601654df0db8aed824225cc)
