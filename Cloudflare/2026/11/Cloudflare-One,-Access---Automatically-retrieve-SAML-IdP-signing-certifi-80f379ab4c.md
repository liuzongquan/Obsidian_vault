---
title: "Cloudflare One, Access - Automatically retrieve SAML IdP signing certificates"
source: "Cloudflare Developers"
category: "Cloudflare"
score: 62
published: "2026-11-18T08:00:00+08:00"
link: "https://developers.cloudflare.com/changelog/post/2026-11-18-saml-idp-certificate-discovery/"
tags: ["Cloudflare Access", "SAML证书", "IdP元数据"]
---

# Cloudflare One, Access - Automatically retrieve SAML IdP signing certificates

Cloudflare Access支持从SAML IdP元数据端点自动获取签名证书，免去逐张上传。

[阅读原文](https://developers.cloudflare.com/changelog/post/2026-11-18-saml-idp-certificate-discovery/)

## 内容

Cloudflare Access can retrieve signing certificates from a SAML identity provider's metadata endpoint. Your IdP can publish replacement certificates without requiring you to upload each one to Access.

In your generic SAML identity provider configuration, set **Signing certificate source** to **Fetch certificates from IdP metadata** and enter the **IdP metadata URL**. The endpoint must return SAML metadata XML over public HTTPS, without authentication or redirects. It must not return a JSON Web Key Set (JWKS).

For API configurations, use `metadata_url` instead of manual certificate fields:

```
{
	"type": "saml",
	"config": {
		"issuer_url": "https://idp.example.com",
		"sso_target_url": "https://idp.example.com/sso",
		"metadata_url": "https://idp.example.com/metadata.xml"
	}
}
```

Access caches the certificates and does not poll the endpoint.

Removing a compromised certificate from metadata does not immediately revoke the cached certificate or existing Access sessions. For setup, planned rotation, and emergency replacement guidance, refer to [Discover IdP signing certificates](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/generic-saml/#discover-idp-signing-certificates).
