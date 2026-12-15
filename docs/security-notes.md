# AutoLoc security notes

## Authentication and authorization

Spring Security is configured with HTTP Basic authentication and an in-memory `UserDetailsService`.

| User | Password | Role | Purpose |
|---|---|---|---|
| `student` | `student123` | `USER` | Authenticated non-admin access |
| `admin` | `admin123` | `ADMIN` | Administrative access |

The credentials are classroom-only examples. Passwords are encoded with `BCryptPasswordEncoder`, so the in-memory configuration does not store plain-text passwords.

## Route rules

Rules are evaluated from top to bottom:

1. `/actuator/health` and `/actuator/prometheus` are public so Prometheus can scrape metrics without credentials.
2. `/api/public/**` is public.
3. `/api/admin/**` requires the `ADMIN` role and is declared before the broader `/api/**` rule.
4. `/api/**` requires either `USER` or `ADMIN`.
5. Every other request requires authentication.

If `/api/admin/**` were placed after `/api/**`, the broader rule would match first and administrators would not be the only users able to reach admin routes.

## Expected responses

| Request | Anonymous | `USER` | `ADMIN` |
|---|---:|---:|---:|
| `GET /api/public/ping` | 200 | 200 | 200 |
| `GET /api/hello` | 401 | 200 | 200 |
| `GET /api/admin/report` | 401 | 403 | 200 |

## 401 vs 403

- `401 Unauthorized` means the request was not authenticated or the credentials were missing/invalid.
- `403 Forbidden` means the user is authenticated but does not have the required role or permission.

## Why BCrypt?

BCrypt is a one-way password hash with a salt and configurable work factor. If the user store is compromised, attackers do not obtain the original passwords directly. Plain-text passwords would expose credentials immediately.

## Limitations of in-memory users

`InMemoryUserDetailsManager` is useful for a classroom exercise because it requires no database schema or login endpoint. It is not suitable for production because:

- users are lost when the application restarts;
- there is no user administration workflow;
- credentials are configured in code;
- roles cannot be managed independently of deployments.

## Moving users to MySQL

A production implementation would load `UserDetails` from a `users`/`roles` schema through a custom `UserDetailsService`, encode passwords with BCrypt when users are created, and keep credentials out of source control.
