---
title: "Spring Cloud 2026.0.0-RC1 (aka Paddington) Has Been Released"
source: "Spring Blog"
category: "综合"
score: 60
published: "2026-10-23T08:00:00+08:00"
link: "https://spring.io/blog/2026/10/23/spring-cloud-2026-0-0-RC1-has-been-released"
tags: ["Spring Cloud", "RC1", "Spring Boot 4.2"]
---

# Spring Cloud 2026.0.0-RC1 (aka Paddington) Has Been Released

Spring Cloud 2026.0.0-RC1发布，基于Spring Boot 4.2.0-RC1，Spring Cloud Bus并入Stream。

[阅读原文](https://spring.io/blog/2026/10/23/spring-cloud-2026-0-0-RC1-has-been-released)

## 内容

On behalf of the community, I am pleased to announce that the Release Candidate 1 (RC1) of the [Spring Cloud 2026.0.0-RC1](https://cloud.spring.io) Release Train is available today. The release can be found in [the Spring milestone repository](https://repo.spring.io/milestone/org/springframework/cloud/spring-cloud-dependencies/2026.0.0-RC1/). You can check out the 2026.0.0-RC1 [release notes for more information](https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2026.0-Release-Notes).

## Notable Changes in the 2026.0.0-RC1 Release Train

This release is based on Spring Boot `4.2.0-RC1`.

Spring Cloud Bus is no longer its own project and has been [incorporated into Spring Cloud Stream](https://github.com/spring-cloud/spring-cloud-stream/tree/v5.1.0-RC1/bus).
The coordinates of all the Spring Cloud Bus artifacts remain the same so the move should be seamless to projects which depend on Spring Cloud Bus.

### Spring Cloud Config

* Spring Cloud Config clients now support OAuth 2 for authorizing with the Config Server ([#2348](https://github.com/spring-cloud/spring-cloud-config/issues/2348))

### Spring Cloud Gateway

* Spring Cloud Gateway MVC now supports websockets ([#3442](https://github.com/spring-cloud/spring-cloud-gateway/issues/3442))

### Spring Cloud Kubernetes

* Spring Cloud Kubernetes Configuration Watcher now has high availability support ([#1828](https://github.com/spring-cloud/spring-cloud-kubernetes/issues/1828))
* Fabric8 upgraded to 8.0.0
* Kubernetes Java Client upgraded to 27.0.0

### Spring Cloud Stream

* Spring Cloud Bus is not part of Spring Cloud Stream ([#3279](https://github.com/spring-cloud/spring-cloud-stream/pull/3279))

The following modules were updated as part of 2026.0.0-RC1:

| Module | Version | Issues |
| --- | --- | --- |
| Spring Cloud Build | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Circuitbreaker | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-circuitbreaker/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Commons | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Config | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Consul | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Function | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Gateway | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Kubernetes | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Netflix | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Openfeign | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-openfeign/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Starter Build | 2026.0.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2026.0.0-RC1)) |
| Spring Cloud Stream | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Task | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-task/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Vault | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.1.0-RC1)) |
| Spring Cloud Zookeeper | 5.1.0-RC1 | ([issues](https://github.com/spring-cloud/spring-cloud-zookeeper/releases/tag/v5.1.0-RC1)) |

As always, we welcome feedback on [GitHub](https://github.com/spring-cloud/), on [Gitter](https://gitter.im/spring-cloud/spring-cloud), on [Stack Overflow](https://stackoverflow.com/questions/tagged/spring-cloud), or on [Twitter](https://twitter.com/SpringCloud).

To get started with Maven with a BOM (dependency management only):

```
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2026.0.0-RC1</version>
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

<repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
</repositories>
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
mavenBom 'org.springframework.cloud:spring-cloud-dependencies:2026.0.0-RC1'
}
}

dependencies {
compile 'org.springframework.cloud:spring-cloud-starter-config'
compile 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
...
}

repositories {
mavenCentral()
maven { url 'https://repo.spring.io/milestone' }
}
```
