---
title: "Spring Cloud 2025.1.5 (aka Oakwood) Has Been Released"
source: "Spring Blog"
category: "综合"
score: 60
published: "2026-11-20T08:00:00+08:00"
link: "https://spring.io/blog/2026/11/20/spring-cloud-2025-1-5-has-been-released"
tags: ["Spring Cloud", "2025.1.5", "CVE修复"]
---

# Spring Cloud 2025.1.5 (aka Oakwood) Has Been Released

Spring Cloud 2025.1.5 发布，基于 Spring Boot 4.0.10，修复多项缺陷与三个 CVE。

[阅读原文](https://spring.io/blog/2026/11/20/spring-cloud-2025-1-5-has-been-released)

## 内容

On behalf of the community, I am pleased to announce that the General Availability (RELEASE) of the [Spring Cloud 2025.1.5](https://cloud.spring.io) Release Train is available today. The release can be found in [Maven Central](https://repo1.maven.org/maven2/org/springframework/cloud/spring-cloud-dependencies/2025.1.5/). You can check out the 2025.1.5 [release notes for more information](https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2025.1-Release-Notes).

## Notable Changes in the 2025.1.5 Release Train

This release is based on Spring Boot `4.0.10`.

This release contains several bug fixes across all projects. For a complete list of what was fixed in this
release see this [GitHub project](https://github.com/orgs/spring-cloud/projects/200).

### Spring Cloud Commons

* Fix `resetBeanToDefaults` transiently nulling nested `@ConfigurationProperties` objects, which could cause `NullPointerException`s in concurrent request threads ([#1727](https://github.com/spring-cloud/spring-cloud-commons/issues/1727))
* Fix config refresh failing and leaving `refreshScope` DOWN when `spring.datasource.connection-fetch=lazy` is used ([#1778](https://github.com/spring-cloud/spring-cloud-commons/issues/1778))
* Fix config refresh failing for a `@ConfigurationProperties` bean that is proxied twice ([#1780](https://github.com/spring-cloud/spring-cloud-commons/issues/1780))
* Correct the `HealthCheckServiceInstanceListSupplier` documentation, which stated that all instances are returned when none are healthy ([#1771](https://github.com/spring-cloud/spring-cloud-commons/issues/1771))

### Spring Cloud Config

* Fix for [CVE-2026-59435](https://spring.io/security/cve-2026-59435) — Spring Cloud Config Server Leaks Backend Git and SVN Credentials via Property Source Names
* Fix for [CVE-2026-59436](https://spring.io/security/cve-2026-59436) — Git Repos Do Not Validate SSH Host Key When Using SSH In Spring Cloud Config Server
* Fix for [CVE-2026-59437](https://spring.io/security/cve-2026-59437) — Man In The Middle Attack Possible When Using Git and SSH With Spring Cloud Config Server
* Fix retrieving properties in YAML or JSON format returning manipulated, incorrect property keys ([#2423](https://github.com/spring-cloud/spring-cloud-config/issues/2423))

### Spring Cloud Consul

* Fix `ConsulDiscoveryClient.getServices()` throwing a `NullPointerException` when Consul has no leader, which left the Gateway's discovery routes empty ([#1040](https://github.com/spring-cloud/spring-cloud-consul/issues/1040))
* Update the `spring.cloud.consul.config.prefixes` documentation ([#746](https://github.com/spring-cloud/spring-cloud-consul/issues/746))

### Spring Cloud Function

* Fix for [CVE-2026-59439](https://spring.io/security/cve-2026-59439) — Spring Cloud Function allows unbounded JSON Collection
* Fix for [CVE-2026-59440](https://spring.io/security/cve-2026-59440) — Potential for arbitrary Class Loading in Spring Cloud Function

### Spring Cloud Gateway

* Fix for [CVE-2026-59425](https://spring.io/security/cve-2026-59425) — Spring Cloud Gateway JsonToGrpc Filter Leaks gRPC ManagedChannel Resources
* Fix for [CVE-2026-59426](https://spring.io/security/cve-2026-59426) — Spring Cloud Gateway Global LocalResponseCache Leaks Responses Across Routes
* Fix for [CVE-2026-59427](https://spring.io/security/cve-2026-59427) — Spring Cloud Gateway LocalResponseCache Stores private and no-store Responses, Leaking Authenticated Content
* Fix for [CVE-2026-59428](https://spring.io/security/cve-2026-59428) — Spring Cloud Gateway WebSocket Routing Filter Does Not Enforce Same-Origin by Default
* Fix parsing of comma-separated `X-Forwarded-*` header values by splitting them into a list before filtering ([#4333](https://github.com/spring-cloud/spring-cloud-gateway/pull/4333))

### Spring Cloud Kubernetes

* Fix for [CVE-2026-59434](https://spring.io/security/cve-2026-59434) — Remote Code Execution In Spring Cloud Kubernetes via ConfigMap/Secret YAML
* The `SimpleEvaluationContext` used to filter service instances no longer enables instance methods ([#2352](https://github.com/spring-cloud/spring-cloud-kubernetes/issues/2352))

### Spring Cloud Netflix

* Fix for [CVE-2026-59433](https://spring.io/security/cve-2026-59433) — Spring Cloud Netflix Eureka Server Credential Leakage via Dashboard

### Spring Cloud Stream

* Fix for [CVE-2026-59441](https://spring.io/security/cve-2026-59441) — Subpackage Deserialization in Spring Cloud Stream
* Upgraded Avro to 1.12.2 ([#3297](https://github.com/spring-cloud/spring-cloud-stream/pull/3297))

The following modules were updated as part of 2025.1.5:

| Module | Version | Issues |
| --- | --- | --- |
| Spring Cloud Build | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-build/releases/tag/v5.0.5)) |
| Spring Cloud Commons | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-commons/releases/tag/v5.0.5)) |
| Spring Cloud Config | 5.0.7 | ([issues](https://github.com/spring-cloud/spring-cloud-config/releases/tag/v5.0.7)) |
| Spring Cloud Consul | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-consul/releases/tag/v5.0.5)) |
| Spring Cloud Function | 5.0.6 | ([issues](https://github.com/spring-cloud/spring-cloud-function/releases/tag/v5.0.6)) |
| Spring Cloud Gateway | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-gateway/releases/tag/v5.0.5)) |
| Spring Cloud Kubernetes | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-kubernetes/releases/tag/v5.0.5)) |
| Spring Cloud Netflix | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-netflix/releases/tag/v5.0.4)) |
| Spring Cloud Starter Build | 2025.1.5 | ([issues](https://github.com/spring-cloud/spring-cloud-release/releases/tag/v2025.1.5)) |
| Spring Cloud Stream | 5.0.5 | ([issues](https://github.com/spring-cloud/spring-cloud-stream/releases/tag/v5.0.5)) |
| Spring Cloud Vault | 5.0.4 | ([issues](https://github.com/spring-cloud/spring-cloud-vault/releases/tag/v5.0.4)) |

As always, we welcome feedback on [GitHub](https://github.com/spring-cloud/), on [Gitter](https://gitter.im/spring-cloud/spring-cloud), on [Stack Overflow](https://stackoverflow.com/questions/tagged/spring-cloud), or on [Twitter](https://twitter.com/SpringCloud).

To get started with Maven with a BOM (dependency management only):

```
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2025.1.5</version>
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
plugins {
  id 'java'
  id 'org.springframework.boot' version '4.0.10'
  id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.example'
version = '0.0.1-SNAPSHOT'
description = 'Demo project for Spring Boot'

repositories {
  mavenCentral()
}

ext {
  set('springCloudVersion', "2025.1.5")
}

dependencies {
  implementation 'org.springframework.cloud:spring-cloud-starter-config'
  implementation 'org.springframework.cloud:spring-cloud-starter-netflix-eureka-client'
  //...
}

dependencyManagement {
  imports {
    mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
  }
}
```
