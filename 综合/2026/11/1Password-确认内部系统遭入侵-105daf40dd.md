---
title: "1Password 确认内部系统遭入侵"
source: "少数派"
category: "综合"
score: 70
published: "2026-11-27T11:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247641007&idx=1&sn=dc5b629a4fc51420de44911368435144"
tags: ["1Password", "GitHub账号入侵", "零知识架构"]
---

# 1Password 确认内部系统遭入侵

1Password 公告称攻击者通过员工 GitHub 账号入侵内部系统，泄露部分用户账户信息与源代码，密码保险库未受影响。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU4Mjg3MDAyMQ==&mid=2247641007&idx=1&sn=dc5b629a4fc51420de44911368435144)

## 内容

少数派 2026-11-27 11:15 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94f3eed4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFZqFDEQ11mvjwCHjCbSLObhT5y3AlZkib4E7u2h94IZJae6hXBL3W0icI15SNVLsvOk1yIibsW8TVbVz8ibaN9NSI0UzxCpMSHWPicBeezUkq6WM%2F0%3Fwx_fmt%3Djpeg)

11 月 25 日，密码管理服务提供商 1Password 发布安全公告，确认攻击者通过一名员工的企业 GitHub 账号入侵其内部系统，导致部分用户账户信息及内部源代码泄露。1Password 表示，用户的密码保险库及其中保存的内容均未受到影响。

1Password 于 11 月 19 日开始调查此次安全事件。攻击者利用被入侵的 GitHub 账号向后端服务植入恶意代码，获取了部分用户的姓名、电子邮箱地址、账户及用户 ID、账户创建及最后登录时间、公钥、安全远程密码（SRP）协议参数，以及部分账户邀请、配置和恢复链接中的令牌。此外，攻击者还窃取了私有代码仓库中的源代码，并获得了 CI/CD 系统的访问权限。

1Password 采用基于零知识架构的端到端加密机制。对于使用传统账户密码登录的用户，1Password 通过双密钥派生机制（Two-Secret Key Derivation，2SKD），将用户设置的账户密码与设备本地随机生成、具有 128 位熵的 Secret Key 相结合，派生用于保护保险库数据的加密密钥。保险库数据在用户设备上完成加密后才同步至服务器，而账户密码及 Secret Key 均不会上传至服务器。此外，1Password 采用安全远程密码（SRP）协议完成身份验证，无需向服务器传输上述两项凭据。因此，即使攻击者取得服务器访问权限乃至保险库的加密数据，在缺少相应解密密钥的情况下，仍难以破解保险库内容。

1Password 表示，此次事件中，用户的密码保险库、账户密码、Secret Key、账户恢复密钥、客户端及浏览器扩展均未受到影响，内部调查亦未发现用户账户遭接管的证据。用户无需修改账户密码，但应警惕冒充 1Password 的钓鱼邮件、短信、诈骗电话及非本人发起的账户恢复请求。

目前，1Password 已禁用受影响的 GitHub 账号，撤销被盗令牌及攻击者建立的访问权限，恢复受影响服务，并轮换或撤销所有可能泄露的内部凭据。作为预防措施，1Password 还将账户邀请及恢复邮件中的验证码由 6 位纯数字升级为 10 位字母与数字组合，并聘请独立网络安全专家验证其事件处置及补救措施。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1b6b5678&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU4Mjg3MDAyMQ%3D%3D%26mid%3D2247641007%26idx%3D1%26sn%3Ddc5b629a4fc51420de44911368435144)
