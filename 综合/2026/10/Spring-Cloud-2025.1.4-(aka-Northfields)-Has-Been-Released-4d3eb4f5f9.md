---
title: "Spring Cloud 2025.1.4 (aka Northfields) Has Been Released"
source: "Spring Blog"
category: "综合"
score: 64
published: "2026-10-23T08:00:00+08:00"
link: "https://spring.io/blog/2026/10/23/spring-cloud-2025-1-4-has-been-released"
tags: ["Spring Cloud", "2025.1.4", "发布列车"]
---

# Spring Cloud 2025.1.4 (aka Northfields) Has Been Released

Spring Cloud 2025.1.4（Northfields）正式发布，基于 Spring Boot 4.0.9 并兼容 4.1.2，包含多项缺陷修复。

[阅读原文](https://spring.io/blog/2026/10/23/spring-cloud-2025-1-4-has-been-released)

## 内容

On behalf of the community, I am pleased to announce that the General Availability (RELEASE) of the [Spring Cloud 2025.1.4](https://cloud.spring.io) Release Train is available today. The release can be found in [Maven Central](https://repo1.maven.org/maven2/org/springframework/cloud/spring-cloud-dependencies/2025.1.4/). You can check out the 2025.1.4 [release notes for more information](https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2025.1-Release-Notes).

## Notable Changes in the 2025.1.4 Release Train

This release is based on Spring Boot `4.0.9` and supports Spring Boot `4.1.2` as well.

This release contains several bug fixes across all projects. For a complete list of what was fixed in this
release see this [GitHub project](https://github.com/orgs/spring-cloud/projects/197).

The following modules were updated as part of 2025.1.4:

| Module | Version | Issues |
| --- | --- | --- |
| Spring Cloud Build | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.0.4)) |
| Spring Cloud Bus | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-bus/releases/tag/v5.0.4)) |
| Spring Cloud Commons | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.0.4)) |
| Spring Cloud Config | 5.0.6 | ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.0.6)) |
| Spring Cloud Consul | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.0.4)) |
| Spring Cloud Function | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.0.5)) |
| Spring Cloud Gateway | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.0.4)) |
| Spring Cloud Kubernetes | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.0.4)) |
| Spring Cloud Netflix | 5.0.3 | ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.0.3)) |
| Spring Cloud Openfeign | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.0.4)) |
| Spring Cloud Starter Build | 2025.1.4 | ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2025.1.4)) |
| Spring Cloud Stream | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.0.4)) |
| Spring Cloud Vault | 5.0.3 | ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.0.3)) |

As always, we welcome feedback on [GitHub](https://github.com/spring-cloud/), on [Gitter](https://gitter.im/spring-cloud/spring-cloud), on [Stack Overflow](https://stackoverflow.com/questions/tagged/spring-cloud), or on [Twitter](https://twitter.com/SpringCloud).

To get started with Maven with a BOM (dependency management only):

```
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2025.1.4</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-config</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
    </dependency>
    ...
</dependencies>
```

or with Gradle:

```
buildscript {
dependencies {
classpath "io.spring.gradle:dependency-management-plugin:1.0.2.RELEASE"
}
}

apply plugin: "io.spring.dependency-management"

dependencyManagement {
imports {
mavenBom 'org.springframework.cloud:spring-cloud-dependencies:2025.1.4'
}
}

dependencies {
compile 'org.springframework.cloud:spring-cloud-starter-config'
compile 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
...
}
```
