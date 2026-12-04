---
title: "Managed Secrets with Spring Vault revisited"
source: "Spring Blog"
category: "综合"
score: 60
published: "2026-12-04T08:00:00+08:00"
link: "https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited"
tags: ["Spring Vault", "密钥轮换"]
---

# Managed Secrets with Spring Vault revisited

Spring 官方博客回顾 Vault 托管密钥十年实践，讲解动态/静态角色凭据轮换与应用侧接入方式。

[阅读原文](https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited)

## 内容

[Managing Secrets with Vault](https://spring.io/blog/2016/06/24/managing-secrets-with-vault) was our first blog post on how Vault helps to manage secrets at scale. Here we are again, 10 years later. This blog post is first of two parts on managed secrets and managed certificates, a topic that looked rather innocent when we started writing. This part covers credentials in motion and a refined arrangement for declaring and consuming secrets in your application.

### Managing secrets

Vault started as storage for credentials in a Key-Value store. It evolved quickly towards a suite of integrations across various databases and services yet the core idea remained stable: A place for secrets that humans or machines can manage.

Spring Vault's support for lease renewal and secret rotation is a key component to keep leases alive as long as your application remains alive. Upon application shutdown leases are revoked or, in the case the application shuts down unintentionally (or loses network connectivity to Vault), leases expire and become invalid. With Vault, the days of a database password staying the same for years are over.

Vault uses two approaches to credential rotation:

* Dynamic roles create a login from a permission scheme, and Vault renews the associated lease until it eventually expires.
* Static roles rotate the password of an existing user and are not tied to a lease, so their rotation requires either polling or some way to refresh them.

With the latest release, we revised our reference documentation on [credential rotation](https://docs.spring.io/spring-vault/reference/vault/credential-rotation.html) so you can find the relevant guidance more easily.

Introducing motion to credentials had by far the most impact on how applications are operated. Yet, rotating credentials on the server is only one part of the issue. The other part is how the credentials get into your application, and specifically into your connection pool. Libraries for cloud services were built with rotating API keys in mind. Connection pools were not. They share long-lived connections across the application because establishing a database connection is expensive.

And do you know what happens with your database connection when credentials change? As so often, the answer is "it depends". It is certainly nothing you want to find out in production, in particular once Vault revokes the previous credentials and data access starts failing with permission errors.

You might have found yourself in the situation of having to wire database credentials into e.g. HikariCP, one of the few JDBC pools that can update its username and password, with code that might be similar to this:

```
RequestedSecret mysql = RequestedSecret.rotating("database/creds/my-mysql-role");
HikariDataSource dataSource = …;

leaseContainer.addLeaseListener(event -> {
	if (event instanceof SecretLeaseCreatedEvent created && mysql.equals(created.getSource())) {
		Map<String, Object> credentials = created.getSecrets();
		String username = (String) credentials.get("username");
		String password = (String) credentials.get("password");

		HikariConfigMXBean config = dataSource.getHikariConfigMXBean();
		config.setUsername(username);
		config.setPassword(password);

		HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
		if (pool != null) {
			pool.softEvictConnections();
		}
	}
});

leaseContainer.addRequestedSecret(mysql);
```

The secret declaration, the listener, and the pool are three loosely coupled pieces that work only if everything is set up the right way. Once rotation has activated new credentials, your application must stop using the old ones. Neither Vault nor Spring can tell when it is a good time to take new credentials into effect, or whether some component is still holding on to a resource using previous credentials, leaving us with:

* No uniform way to rotate credentials
* Only a few drivers and pools support credential rotation
* No coordination of credential rotation

That's pretty much the state of things since Vault arrived in the Java ecosystem in 2016.

### Managed secret

Over time, we came to accept that some factors, such as pools and drivers, are not ours to change. What we can change is the link between a secret and its consumer.

Coming from a very different task (managing certificates), we noticed that the relationship between a secret and its consumer had always existed but was never explicit. It lived in implicit links between the secret definition, lifecycle components, and the consumer, and it worked as long as things were set up the right way. Loose coupling comes at a price at the expense of locality:

* Code distributed across multiple classes
* Functionality of a single concern scattered across components
* Net result: No single place for a single secret

Flexibility is great but if you have to overcome so much flexibility to achieve a simple thing, then flexibility becomes a problem on its own.

Spring Vault 4.1 introduced `ManagedSecret` (the missing Link [🧝‍♂️](https://en.wikipedia.org/wiki/Link_(The_Legend_of_Zelda))️):

```
ManagedSecret managed = ManagedSecret.rotating("database/creds/my-mysql-role", secrets -> {
	secrets.as(UsernamePassword::from).applyTo((username, password) -> {
		pool.setUsername(username);
		pool.setPassword(password);

		HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
		if (pool != null) {
			pool.softEvictConnections();
		}
	});
});
```

Managed secrets combine secret declaration with their consumer and an optional error consumer through a functional programming model. Declaration and code acting on it now live in one place, and the API stays out of the way.
Whenever Vault creates or rotates the secret, Spring Vault calls your lambda. Its fluent API eliminates unnecessary noise and the functional primitives provide a minimal yet strong foundation for expressive and readable code that you can build on.

`UsernamePassword` is an extension that ships with the `ManagedSecret` API. We felt it is a great fit for the common case of Vault's dynamic credential engines. You can find its outline below:

```
interface UsernamePassword {

	String getUsername();

	CharSequence getPassword();

	default void applyTo(UsernamePasswordConsumer consumer) {
		consumer.accept(getUsername(), getPassword());
	}

	static UsernamePassword from(ManagedSecret.SecretAccessor accessor) {
		return …;
	}

}
```

`ManagedSecret` is designed to be a natural candidate for `@Bean` methods. You can find the full example at [`CredentialRotationTests`](https://github.com/mp911de/spring-cloud-vault-config-samples/blob/06be98692a124d54c9eb11c696352a808a5a6e09/spring-cloud-vault/mysql/src/test/java/example/mysql/CredentialRotationTests.java#L127).

There is one arrangement where `ManagedSecret` requires a bit of attention. Using a Spring Cloud Vault-managed secret with a connection pool, similar to the one above, typically comes with a configuration as follows:

**`application.yaml`**

```
spring.config.import: vault://

spring.cloud.vault.databases.mysql:
    enabled: true
    role: my-mysql-role
```

Configuration properties declare a Config Data import and enable Spring Cloud Vault's database backend. What matters here is the order of events during application startup.

1. Config Data imports request their secrets early through `SecretLeaseContainer` because infrastructure components need credentials before anything else happens.
2. `ManagedSecret` beans register with the same `SecretLeaseContainer` later, during bean factory bootstrapping. At that point the initial secret has already been delivered without any `ManagedSecret` being involved. Spring Vault does not cache secrets.

Later, during runtime, a duplicate `ManagedSecret` is therefore notified on rotations and errors only, which is what the pattern above needs for subsequent credential rotation. So if you are missing `ManagedSecret` events, check first whether requested secret paths overlap.

### Part 2: Managed certificate

So far, we have discussed managed secrets in the form of credentials.
Encryption key and trust material is a specialized form of sensitive information that can be managed by Vault's PKI engine. This is exactly where the next part will continue.

Until then, if you are missing something, let us know through the issue trackers for [Spring Vault](https://github.com/spring-projects/spring-vault/issues) or [Spring Cloud Vault](https://github.com/spring-cloud/spring-cloud-vault/issues).
