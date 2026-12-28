# Design decisions

Short notes on why ShopFlow is built the way it is. Newest at the bottom.

---

## 1. Local database: dedicated user with least privilege

**Date:** 17 Dec 2026 · **Phase:** 0

**Decision**

- The app connects to MySQL as a dedicated user, `shopflow@localhost`, never as `root`.
- That user has privileges on `shopflow_db` only, listed explicitly:
  `SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES`.
- `root` is kept for administration: creating databases, users and grants.

**Why**

- The app's password is the one most likely to leak (environment variables, CI, containers, logs).
  If it does, the damage is limited to `shopflow_db`: no other databases, no user management.
- An explicit list instead of `GRANT ALL` means every privilege can be explained.
  `ALL` would also give triggers, routines, events, views and table locks, which ShopFlow does not use.
- The structure privileges (`CREATE, ALTER, DROP, INDEX, REFERENCES`) are there for Flyway migrations.
  `REFERENCES` is needed for foreign keys in MySQL 8.
- `@'localhost'` means the account cannot log in from another machine.

**Production (Phase 7, AWS RDS)**

- The RDS master user plays the role of `root`: admin only, never in the app.
- Split into two users:
  - a **migration user** with the full list, used by Flyway
  - an **app user** with only `SELECT, INSERT, UPDATE, DELETE`
- Then even an SQL injection bug cannot drop or alter tables.
- Locally, one user is enough and keeps setup simple.

---

## 2. Character set and collation: `utf8mb4` / `utf8mb4_0900_ai_ci`

**Date:** 17 Dec 2026 · **Phase:** 0

**Decision**

```sql
CREATE DATABASE shopflow_db
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_0900_ai_ci;
```

**Why**

- `utf8mb4` stores all of Unicode, including emoji and non-Latin scripts.
  MySQL's older `utf8` (`utf8mb3`) only stores 3 bytes per character and fails on emoji.
- `utf8mb4_0900_ai_ci` is accent-insensitive and case-insensitive:
  - a `UNIQUE` email column treats `Thandi@mail.com` and `thandi@mail.com` as the same value,
    so nobody can register twice by changing the case
  - product search is case-insensitive without extra code
- These are already MySQL 8.4's defaults, but they are written out so the database behaves
  the same on any server, including RDS, whose defaults can be changed in its parameter group.

**Related:** table names are always lowercase (`products`, `orders`), because MySQL on Windows
treats table names as case-insensitive while RDS (Linux) treats them as case-sensitive.

---

## 3. Configuration: one base file plus a profile per environment

**Date:** 20 Dec 2026 · **Phase:** 0

**Decision**

- `application.yml` holds what every environment shares. `application-dev.yml`, `-test.yml` and `-prod.yml`
  hold only what differs.
- The profile is chosen when the app starts (`SPRING_PROFILES_ACTIVE=prod` on AWS, `@ActiveProfiles("test")`
  in tests), never in code. The same jar runs everywhere: build once, configure per environment.
- `spring.profiles.default: dev`, not `spring.profiles.active: dev`.
- Database values are placeholders: `${DB_URL}`, `${DB_USERNAME}`, `${DB_PASSWORD}`.

**Why**

- `default` only applies when no profile is chosen, so it says what we mean: "dev on my PC unless told otherwise".
  `active` in a file reads as "always dev" and can mix dev settings into another environment.
- Placeholders keep real values out of this public repo. A missing variable stops the app at startup with an error
  naming it, instead of connecting somewhere unexpected.
- Risk: if `SPRING_PROFILES_ACTIVE=prod` is forgotten on AWS, the app runs with dev settings.
  To be guarded against in the deployment configuration (Phase 7).

---

## 4. `ddl-auto: validate`, with Flyway owning the schema

**Date:** 20 Dec 2026 · **Phase:** 0

**Decision:** Hibernate only checks that entities match the tables at startup. It never changes the schema.
All schema changes are Flyway migrations.

**Why**

- Every schema change is a versioned, reviewed SQL file in Git, and runs the same way on every database.
- A mismatch (e.g. a field added without a migration) stops the app at startup, instead of failing later in production.
- `update` would let Hibernate change tables itself: untracked, unreviewed, and unable to rename or safely drop anything.

---

## 5. `open-in-view: false`, and DTO records instead of entities

**Date:** 20 Dec 2026 · **Phase:** 0

**Decision**

- `spring.jpa.open-in-view: false`: the database session lasts only as long as the `@Transactional` service method,
  not the whole HTTP request.
- Services copy entities into response records (DTOs) while the session is open. Controllers return only records.

**Why**

- With the default (`true`), lazy-loaded fields can be fetched by the controller or by Jackson while writing JSON.
  That hides extra queries (and N+1 problems) and keeps the database connection busy for the whole request.
- With `false`, that mistake fails straight away in development with `LazyInitializationException`.
- DTOs are **opt-in**: only fields put in the record reach the JSON. Returning entities with `@JsonIgnore` is **opt-out**:
  a forgotten annotation leaks the field (e.g. `passwordHash`, `costPrice`).
- One entity can have several records for different endpoints, and the database and the API can change separately.

---

## 6. SQL and debug logging only in dev

**Date:** 20 Dec 2026 · **Phase:** 0

**Decision:** `application-dev.yml` sets `com.shopflow: debug` and `org.hibernate.SQL: debug`, with `format_sql: true`.
No other profile logs SQL.

**Why**

- In dev, seeing every query shows how lazy loading works and makes N+1 problems visible.
- `org.hibernate.SQL: debug` goes through the logging system (timestamps, levels, can be switched off),
  unlike `spring.jpa.show-sql: true`, which prints straight to the console.
- In prod, SQL logging would fill CloudWatch with noise, cost money and could expose customer data.
  If it is ever needed for a bug, switch it on briefly with an environment variable and never commit it.
