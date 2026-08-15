# CrawlSEO — Kamal deploy

Deploys [CrawlSEO](https://github.com/crawlseo/crawlseo) to `crawlseo.yourdomain.com` with
Kamal, using kamal-proxy for TLS and a dedicated PostgreSQL accessory.

No application code here. The `Dockerfile` is a one-line wrapper over CrawlSEO's
published image, so Kamal builds and pushes it to your own registry namespace.

## Before the first deploy

1. **DNS.** `crawlseo.yourdomain.com` needs an A record pointing at the server _before_
   deploying, or the Let's Encrypt challenge fails.

2. **Google OAuth.** In Google Cloud Console, register this exact redirect URI:

   ```
   https://crawlseo.yourdomain.com/api/auth/callback/google
   ```

   Sign-in fails without it — the app has no other auth method.

3. **Generate secrets:**

```bash
openssl rand -hex 32
```

4. **Create `.env.production`** (gitignored):

```
KAMAL_REGISTRY_USERNAME=<username>
KAMAL_REGISTRY_PASSWORD=ghp_your_token_with_write_packages
POSTGRES_PASSWORD=a-strong-random-password
NEXTAUTH_SECRET=<openssl rand -hex 32>
APP_SECRET=<openssl rand -hex 32>
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
```

5. **Install:**

```bash
bundle install
```

## Deploy

First time — installs Docker, kamal-proxy, and boots the database accessory:

```bash
dotenv -f .env.production bin/kamal setup -d production
```

Afterwards:

```bash
dotenv -f .env.production bin/kamal deploy -d production
```

## Operating

```bash
dotenv -f .env.production bin/kamal app logs -f -d production
```

```bash
dotenv -f .env.production bin/kamal accessory logs db -d production
```

```bash
dotenv -f .env.production bin/kamal app exec --reuse -d production "sh"
```

## Notes

- **Database.** A dedicated `postgres:18-alpine` accessory, deliberately with no
  published port: the host already runs another postgres on 5432, and keeping
  this one unpublished avoids the collision and keeps it off the public
  internet. The app reaches it over the internal Docker network as
  `crawlseo-db`. Data persists in Kamal's accessory directory on the host.
- **Migrations** run automatically on container start (Prisma), so no separate
  migrate step is wired up.
- **`NEXTAUTH_URL`** must match the public origin exactly, and `AUTH_TRUST_HOST`
  is set because the app sits behind a reverse proxy.
- **Upgrading.** The `Dockerfile` tracks `:latest`; the daily workflow rebuilds
  and picks up new upstream releases. Pin a tag there for reproducible deploys.
