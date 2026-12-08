# Smart Campus — Admin Backend

Backend for a smart-campus admin console: user, role and permission management secured with Shiro + JWT. Built with Spring Boot and Spring Data JPA on MySQL.

## Features

- **JWT login**: a token is issued at sign-in and checked on every request by a custom filter
- **Shiro authorisation**: custom realm that loads a user's roles and permissions (RBAC)
- **RBAC data model**: `SysUser`, `Role`, `Permission` and `RolePermission` entities with JPA repositories
- **Unified responses**: one `ResponseResult` / `ResultCode` wrapper applied by a global response handler, plus a dedicated Shiro exception type

## Tech Stack

| Layer | Technologies |
|---|---|
| Framework | Spring Boot 2.3, Spring Web |
| Security | Apache Shiro, JWT (java-jwt) |
| Data | Spring Data JPA (Hibernate), MySQL, HikariCP |
| Utilities | Lombok, Hutool, Fastjson |

## Project Structure

```
src/main/java/com/soft1851/smart/campus/
├── config/shiro/   ShiroConfig, CustomRealm, JWTToken
├── filter/         JWTFilter (token check on each request)
├── controller/     JWTController (login / token endpoints)
├── model/entity/   SysUser, Role, Permission, RolePermission
├── repository/     JPA repositories
├── handler/        GlobalResponseHandler
├── constant/       ResponseResult, ResultCode
└── utils/          JWTUtil
```

## Running Locally

1. Create a MySQL database and set the connection in `src/main/resources/application-dev.yml` (tables are created by JPA, `ddl-auto: update`).
2. Start the app:

```bash
./mvnw spring-boot:run
```

The API listens on `http://localhost:8080`.
