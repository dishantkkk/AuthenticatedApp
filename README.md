# Spring Security 6 JWT Auth (AuthenticatedApp)

A clean reference implementation of **stateless JWT authentication** with **Spring Boot 3** and **Spring Security 6**. Users register and log in, receive a JWT signed with an RSA key pair, and access endpoints protected by role (USER / ADMIN).

## ✨ Features
- Registration and login endpoints that return a signed JWT
- **RSA key pair** generated at startup to sign and verify tokens (`KeyGeneratorUtility`, `RSAKeyProperties`)
- Spring Security 6 `SecurityFilterChain` with the **OAuth2 Resource Server** JWT decoder
- Role-based access: `/api/user/**` for users, `/api/admin/**` for admins
- Users and roles stored with Spring Data JPA in MySQL; a default admin is created at startup

## 🔌 API

| Method | Endpoint | Access |
|---|---|---|
| POST | `/api/auth/register` | Public |
| POST | `/api/auth/login` | Public, returns a JWT |
| GET | `/api/user/` | USER or ADMIN |
| GET | `/api/admin/` | ADMIN only |

```bash
curl -X POST localhost:8080/api/auth/register -H "Content-Type: application/json" -d '{"username":"demo","password":"demo123"}'
curl -X POST localhost:8080/api/auth/login    -H "Content-Type: application/json" -d '{"username":"demo","password":"demo123"}'
curl localhost:8080/api/user/ -H "Authorization: Bearer <jwt>"
```

## 🛠️ Tech stack
Java 17 · Spring Boot 3.1 · Spring Security 6 · OAuth2 Resource Server (Nimbus JWT) · Spring Data JPA · MySQL · Lombok

## ▶️ Run locally
1. Create a MySQL database and update `src/main/resources/application.yml`.
2. Run `./mvnw spring-boot:run`.

---
Built by [Dishant Kushwaha](https://dishantkkk.vercel.app) · [LinkedIn](https://www.linkedin.com/in/dishantkkk)

## Configuration

Set `DB_PASSWORD` (and `DB_USERNAME` if not `root`) before running.
