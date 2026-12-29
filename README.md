# stack-timescaledb

Production-oriented TimescaleDB stack with:

- TLS certificates from Let's Encrypt (DNS-01 via Cloudflare)
- Automatic certificate renewal
- Automatic PostgreSQL TLS reload after certificate updates
- Host data directory permission fix before DB startup
- Local Docker log driver with rotation

## Files

- Compose stack: [`compose.yaml`](/Users/Shared/Projects/repos/mine/stack-timescaledb/compose.yaml)
- HAProxy example (SNI TCP routing): [`haproxy.cfg`](/Users/Shared/Projects/repos/mine/stack-timescaledb/haproxy.cfg)
- Environment template: [`.env.sample`](/Users/Shared/Projects/repos/mine/stack-timescaledb/.env.sample)

## Prerequisites

- Docker + Docker Compose plugin
- A DNS record for your DB domain pointing to your HAProxy/public endpoint
- Cloudflare zone with API token capability

## Configuration

1. Copy the sample env file:

   ```bash
   cp .env.sample .env
   ```

2. Edit `.env` and set at least:

   ```dotenv
   DB_DOMAIN=db1.example.com
   ACME_EMAIL=admin@example.com
   POSTGRES_PASSWORD=your_strong_password
   CLOUDFLARE_API_TOKEN=your_cloudflare_token
   ```

3. Optional image overrides (already pinned by default):

   ```dotenv
   TIMESCALEDB_IMAGE=timescale/timescaledb:2.32.3-pg18
   CERTBOT_IMAGE=certbot/dns-cloudflare:v5.12.1
   ```

## Cloudflare API token

Create a Cloudflare API token to enable automatic Let's Encrypt certificate issuance and renewal using DNS-01 validation.

1. Open the [Cloudflare API Tokens dashboard](https://dash.cloudflare.com/profile/api-tokens).
2. Click **Create Token**.
3. Select the **Edit zone DNS** template.
4. Configure the following settings:

   | Setting | Value |
   |---|---|
   | Token name | Let's Encrypt - TimescaleDB |
   | Permissions | `Zone → DNS → Edit` |
   | Zone Resources | `Include → Specific zone → YOUR_DOMAIN` |
   | Client IP Filtering | Optional |
   | TTL | Leave empty |

5. Click **Continue to summary → Create Token**.
6. Copy the generated token and add it to your `.env` file:

   ```dotenv
   CLOUDFLARE_API_TOKEN=your_api_token
   ```

> **Security:** Restrict the token to the required DNS zone. Never commit the token or `.env` file to Git.

Certbot automatically creates and removes the required DNS challenge records. No manual DNS configuration is needed for certificate renewal.

## Run

```bash
docker compose up -d
```

## Service behavior

- `db-permissions` runs once before DB startup and enforces ownership/mode on `./data`.
- `certbot` issues/renews certificates and publishes them into the shared `tls` volume.
- `db` starts only after:
  - `db-permissions` completes successfully
  - `certbot` reports healthy certificate files
- `tls-reloader` watches certificate updates and runs `SELECT pg_reload_conf();`.

## Verify connection

```bash
psql "host=${DB_DOMAIN} \
      port=5432 \
      dbname=app \
      user=postgres \
      sslmode=verify-full \
      sslrootcert=system \
      sslnegotiation=direct \
      gssencmode=disable"
```

## Logs

All services use Docker `local` logging driver with rotation (configured in `compose.yaml` shared anchor).

## Notes

- Never commit `.env` or any secrets.
- `./data` is a host bind mount and persists database files across container recreation.