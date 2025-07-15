# 🔐 Authentication Strategy Discussion

## ✅ Summary

This note captures the decision-making process and rationale for choosing a **Basic Authentication strategy** for the PoC implementation of the sentiment analysis backend service.

---

## 🔍 Use Case Overview

- This is a **backend-only service**, accessed exclusively by **trusted server-side clients**.
- For the PoC, we aim to balance **security**, **ease of implementation**, and **developer productivity**.
- The authentication mechanism should be easy to **test**, **rotate**, and **evolve** in the future.

---

## 🔐 Auth Options Considered

| Strategy                       | Pros                                                                | Cons                                                               | Suitability             |
|-------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------|-------------------------|
| **Basic Auth (Chosen)**       | Standards-compliant, Spring Boot support, easy tooling              | Requires managing user:password credentials                        | ✅ Chosen for PoC        |
| **API Key (Custom Header)**   | Simple, flexible, fast setup                                        | Custom validation logic required                                   | Viable alternative       |
| **JWT / Bearer Tokens**       | Expiry, stateless, metadata-rich tokens                            | Requires signing, validation, and token issuance                  | Future-ready option      |
| **OAuth2 Client Credentials** | Enterprise-grade, scopes, revocation                              | Heavy setup, requires IdP                                         | Enterprise integration   |
| **mTLS (Mutual TLS)**         | Very secure, identity via certs                                     | Complex infrastructure and cert lifecycle                         | Internal-only networks   |

---

## 🧠 Rationale for Choosing Basic Auth

For the PoC, we’re prioritizing:

- ✅ **Ease of integration** — Spring Boot offers seamless support via Spring Security.
- ✅ **Tooling compatibility** — Works out-of-the-box with `curl`, Postman, and most HTTP clients.
- ✅ **No need for custom filters** — Unlike API keys, no need to implement custom interceptors.
- ✅ **Easy rotation** — Passwords can be rotated via environment variables or secrets.
- ✅ **Credential traceability** — Usernames can encode purpose (e.g., `client-a`, `service-b`).

---

## 🛠️ Implementation Notes

- Authentication handled by **Spring Security**’s in-memory user store for the PoC.
- Credentials are loaded via **environment variables** to allow for easy overrides per deployment.
- Supports multiple users to facilitate **credential rotation** during a handover window.

Example config:
```yaml
spring.security.user.name: ${APP_USER}
spring.security.user.password: ${APP_PASSWORD}


📚 References
- Spring Security Basic Auth: https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/basic.html

Spring Boot Externalized Configuration: https://docs.spring.io/spring-boot/docs/current/reference/html/features.html#features.external-config

RFC 7617 – Basic Authentication Scheme: https://datatracker.ietf.org/doc/html/rfc7617

