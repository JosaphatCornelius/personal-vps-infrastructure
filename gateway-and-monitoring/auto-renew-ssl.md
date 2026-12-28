# Auto-renewing wildcard SSL for APISIX (acme.sh)

Covers `example.com` and `*.example.com`, using Let's Encrypt and acme-dns. DNS stays at your DNS provider.

> The public `auth.acme-dns.io` server can influence certificate issuance for this domain. Self-host acme-dns if that's a concern.

Run everything as root (`sudo -i`).

## 1. Install tools

```bash
apt update && apt install -y curl jq cron
curl https://get.acme.sh | sh -s email=YOUR_EMAIL
```

## 2. Register with acme-dns

```bash
curl -X POST https://auth.acme-dns.io/register
```

Save the `username`, `password`, `subdomain` and `fulldomain` values.

## 3. Add the DNS record (your DNS provider)

| Type  | Host              | Value                      |
|-------|-------------------|----------------------------|
| CNAME | `_acme-challenge` | `fulldomain` from step 2   |

Keep this record. Renewals need it.

## 4. Issue the certificate

```bash
export ACMEDNS_BASE_URL="https://auth.acme-dns.io"
export ACMEDNS_USERNAME="..."
export ACMEDNS_PASSWORD="..."
export ACMEDNS_SUBDOMAIN="..."

~/.acme.sh/acme.sh --issue --server letsencrypt --dns dns_acmedns \
  -d example.com -d '*.example.com'
```

## 5. Create the upload script

`/usr/local/bin/apisix-cert.sh`:

```bash
#!/bin/bash
set -euo pipefail
ADMIN_KEY="YOUR_ADMIN_KEY"
DIR=/etc/apisix-certs

jq -n --rawfile cert $DIR/fullchain.pem --rawfile key $DIR/privkey.pem \
  '{cert: $cert, key: $key, snis: ["example.com", "*.example.com"]}' |
curl -fsS -X PUT http://127.0.0.1:9180/apisix/admin/ssls/YOUR_SSL_ID \
  -H "X-API-KEY: $ADMIN_KEY" -d @-
```

## 6. Install the certificate and renewal hook

```bash
mkdir -p /etc/apisix-certs && chmod 700 /etc/apisix-certs
chmod 700 /usr/local/bin/apisix-cert.sh

~/.acme.sh/acme.sh --install-cert -d example.com \
  --fullchain-file /etc/apisix-certs/fullchain.pem \
  --key-file /etc/apisix-certs/privkey.pem \
  --reloadcmd /usr/local/bin/apisix-cert.sh
```

## 7. Verify

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -issuer -dates

crontab -l | grep acme.sh
```

## Maintenance

- Update acme.sh: `~/.acme.sh/acme.sh --upgrade`
- Re-upload the current certificate: `/usr/local/bin/apisix-cert.sh`
- `jq: command not found` with a `400` error: install `jq`, then re-run the script.
- Never commit the admin key or acme-dns credentials to git.
