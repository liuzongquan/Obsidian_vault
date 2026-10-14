---
title: "谷歌借助 AI 与差分模糊测试将 C 语言依赖库改写为 Rust"
source: "InfoQ 中文"
category: "人工智能"
score: 78
published: "2026-10-13T19:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294925&idx=3&sn=723cf75ff79a04c4e2ad05d2a11cb02c"
tags: ["Gemini", "C转Rust", "内存安全"]
---

# 谷歌借助 AI 与差分模糊测试将 C 语言依赖库改写为 Rust

谷歌安全团队用Gemini将giflib的C代码迁移为ABI兼容的Rust库，并修复未公开零日漏洞。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294925&idx=3&sn=723cf75ff79a04c4e2ad05d2a11cb02c)

## 内容

InfoQ 2026-10-13 19:40 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8613bd2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNiaAnvPZWakp5O172KdmgnS7dxNYrtdOR8L8cFBiaFGcBoyAyoztMF75mvvlRhmZEjeMjrZvxFJpQ9JmZNqTIdD6NTp9BQFbsfB8%2F0%3Fwx_fmt%3Djpeg)

谷歌安全团队推出一种方案，用 Rust 语言替换 giflib 图像处理库中的传统 C 语言代码，旨在解决原生存在的内存漏洞。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Olimpiu Pop

译者 | 明知山

谷歌安全团队验证了一条消除遗留基础设施中内存漏洞的新路径——利用 Gemini 将 C 语言代码库翻译成内存安全的 Rust 等价代码。该项目的改造对象是 giflib——一个约 3000 行代码的图像处理库，经常在无沙箱隔离的情况下解码不受信任的用户输入。团队用 Rust 编写了一个 ABI 兼容、可直接替换的库，停用了进程隔离沙箱、保持原有延迟不变，并在漏洞 CVE-2026-26740 被公开编目之前修复了一个尚未打补丁的堆写入零日漏洞。

内存损坏类漏洞在成熟 C/C++ 代码栈的高危安全漏洞中约占 70%。软件工程师 Bastian Kersting 和 Max Hils 没有选择耗时数年的手动移植，也没有完全依赖运行时边界检查，而是设计了一个围绕自主反馈循环的三阶段自动化迁移流程。

首先，团队使用一次性提示词让 Gemini 将 C 语言库的完整逻辑移植到 Rust。由于该库需要透明地替换现有共享对象而不破坏下游调用方，工程师保留了原有的导出符号和结构体定义。在最初几轮实现中，外部函数接口（FFI）建模引入了不安全的裸指针语义，需要人工检查并细化指针所有权和生命周期不变量。最后，自动化差异测试引擎检测到行为差异，并将失败的执行轨迹反馈给模型迭代生成补丁。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6037701&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgY3icVtpxUiaMIp1GIicGxsrhiczicCyMv9Jr0R0yNPwt4cIRXMkay1eWrJNArDicmPnL6pu2aOk2MLkicM7Oia0Y7iaoXVY6wIJGCqMEo%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图片来源：基于博客原文内容使用 Gemini 生成。

为了避免跨 C 语言边界传递指针时产生未定义行为，FFI 封装层会从裸指针重建安全的 Rust 句柄：

```
#[no_mangle]  
pub unsafe extern "C" fnDGifCloseFile(  
    gif_file: *mut GifFileType,  
    error_code: *mut c_int,  
) -> c_int {  
    if gif_file.is_null() {  
        return GIF_ERROR;  
    }  
    let mut handle = Box::from_raw(gif_file as *mut GifFilePrivate);  
    match handle.close() {  
        Ok(_) => GIF_OK,  
        Err(e) => {  
            if !error_code.is_null() {  
                *error_code = e.to_raw();  
            }  
            GIF_ERROR  
        }  
    }  
}
```

将自动生成的代码部署到核心业务基础设施，必须证明它和原 C 语言实现的语义完全等价。团队搭建了一个验证流水线，对超过 3000 万个真实的 GIF 文件进行大规模回归解码测试，确保逐比特渲染结果的一致性。

与此同时，一个自动化 差异模糊测试器 连续六天对两个运行时进行并排迭代，累计执行 2 亿次迭代没有发现功能漂移。测试套件还加入了对抗性 LLM 评估提示词，用于分析两个代码仓库，寻找潜在的行为分歧。该验证流水线在 LZW 解压器中发现了一个未处理的边缘情况，并标记出一个内部遗留的越界写入漏洞——该问题由早期原始 C 源码的一个内部补丁引入。

该项目最有力的验证出现在预发布阶段。一位外部安全研究人员在上游 giflib 中发现了一个越界堆写入漏洞，后被编目为 CVE-2026-26740。在漏洞公开披露前，谷歌这套 Rust 替代版本的生产节点从底层就不受该漏洞影响，这表明架构级的语言迁移能够从根本上预先杜绝一整类漏洞。

用 Rust 替换 C 语言库时，人们常常担心强制边界检查会带来运行时开销。全球图像解码集群的生产监控数据表明，Rust 二进制程序和原版 C 语言程序运行性能持平。而且，内存安全保障直接被移入类型系统，平台工程师因此可以移除之前为隔离图像解码任务而设置的传统操作系统沙箱。去掉这层进程隔离边界后，P99 尾部延迟显著降低。

尽管性能有所提升，作者也指出：AI 代码翻译并非可以完全放手不管的灵丹妙药。每当上游发布新功能或架构改动时，将上游 C 语言依赖分叉成 Rust 库都会带来持续的维护分叉。此外，外部函数接口封装仍然需要领域专家介入，防止生命周期泄漏，保证线程安全约束不被破坏。

r/rust 和 Hacker News 上的相关讨论普遍认可这一成果，同时也在争论 AI 辅助移植的实用性与安全性：评论者称赞了谷歌严谨的差异模糊测试框架——它捕捉到了谷歌自家遗留 C 语言补丁中的一个既有的越界写入漏洞——但大家对“一次性直接翻译”方案提出很多质疑，指出人工审计细微语义退化、修复不安全的 C FFI 边界所需要的工作量往往远超代码生成本身。许多人认为，如果代码库的规模超出 giflib 这类简单、自包含的项目，采用确定性转译器（如 c2rust），再借助 AI 重构为安全、地道的 Rust 代码，会更加可靠。

谷歌已经把生成的库开源，项目名叫 giflib-rs，供那些考虑对基础工具做自动语言迁移的团队作为参考实现。

查看英文原文：

<https://www.infoq.com/news/2026/09/c-rust-rewrite/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

今日好文推荐

[Meta 新模型杀回AI第一梯队，Alexandr Wang 亲述 Muse 7个月翻身内幕](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294890&idx=1&sn=848d1b525d42640af8cf55e79a65d4b1&scene=21#wechat_redirect)

[软件完蛋了吗？REA三天狂揽12万星：无需源码，Agent就能克隆一切软件](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294836&idx=1&sn=b9c9523d4298f69b3eb4ea743c2329ae&scene=21#wechat_redirect)

[DeepSeek被曝新融资至少800亿；微软发布类Jev决策模型，速度约GPT-6 Sol 35倍；Node.js之父加入Cloudflare，Deno一年后停止开发｜Q资讯](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294780&idx=1&sn=22f666e51650d071d09c0df32d7bf7b3&scene=21#wechat_redirect)

[Meta、OpenAI、Google集体杀入，个人Agent一夜爆红：YC CEO说真正的 AGI 已经在你电脑里](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651294765&idx=1&sn=f49a9a475ab611e59a6b7bf8bd08ec84&scene=21#wechat_redirect)

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecae54c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif)**

[阅读原文](https://www.infoq.cn/article/LVsjSV4pIlh3Liz0KZZE)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=31cc8ceb&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651294925%26idx%3D3%26sn%3D723cf75ff79a04c4e2ad05d2a11cb02c)
