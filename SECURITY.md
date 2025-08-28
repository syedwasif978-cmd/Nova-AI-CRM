# Security Policy

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.x` (latest) | ✅ |
| `< 1.0` | ❌ |

---

## Reporting a Vulnerability

**Please do NOT open a public GitHub issue for security vulnerabilities.**

If you discover a security vulnerability, please report it responsibly:

1. Email the maintainers directly at the email listed in the repository profile.
2. Include a clear description of the vulnerability, steps to reproduce, and potential impact.
3. You will receive an acknowledgement within **48 hours**.
4. We aim to release a patch within **7 days** of confirmation.
5. We will publicly credit you in the release notes (unless you prefer to remain anonymous).

---

## Security Best Practices for Deployment

When running NovaCRM in production, follow these guidelines:

- **Rotate `API_SECRET_KEY`** to a cryptographically random 32+ character string.
- **Set `ENVIRONMENT=production`** — this disables the `/docs` Swagger UI and enforces strict CORS.
- **Never commit `.env`** — it is listed in `.gitignore`. Use a secrets manager (e.g., AWS Secrets Manager, HashiCorp Vault) in production.
- **Restrict CORS origins** by configuring your reverse proxy (Nginx/Caddy) and removing wildcard `allow_origins`.
- **Enable `SENTRY_DSN`** for real-time error tracking and alerting.
- **Run behind a reverse proxy** (Nginx, Caddy, or an AWS ALB) — never expose Uvicorn directly to the internet.
- **Use PostgreSQL** in production instead of the SQLite default for session persistence.
