---
title: "Cloudflare One, Gateway - Application Library now supports custom applications"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 60
published: "2026-10-15T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-10-15-app-library-custom-applications/"
tags: ["Cloudflare One", "Application Library", "自定义应用"]
---

# Cloudflare One, Gateway - Application Library now supports custom applications

Cloudflare One 的 Application Library 支持创建自定义应用并用于 Gateway 策略，属基础设施更新。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-10-15-app-library-custom-applications/)

## 内容

Starting today, you can create [custom applications](https://developers.cloudflare.com/cloudflare-one/team-and-resources/app-library/custom-applications/) in the [Application Library](https://developers.cloudflare.com/cloudflare-one/team-and-resources/app-library/) and reference them in Gateway DNS, Network, and HTTP policies. You can define an application with hostnames, IP subnets, or both. Then, optionally add TCP or UDP ports or port ranges to restrict HTTP and Network matching.

![Custom application form with a name, application ID, category, two hostnames, and a TCP port 443 constraint](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1928,height=1108,format=webp/_astro/custom-application-create.hLzR_NQZ.png)

This release also improves search and filtering in the Application Library, updates the interfaces, data, and metrics used to review applications, and makes it easier to select and manage applications in the Gateway policy builder.

![Gateway HTTP policy builder with a custom application selected in the Application selector under the Artificial Intelligence category](https://developers.cloudflare.com/cdn-cgi/image/onerror=redirect,width=1472,height=1324,format=webp/_astro/custom-application-gateway-policy-builder.DFnrNoHS.png)

For more information, refer to [Custom applications](https://developers.cloudflare.com/cloudflare-one/team-and-resources/app-library/custom-applications/) and [Applications and app types](https://developers.cloudflare.com/cloudflare-one/traffic-controls/application-app-types/).
