# Upgrading a docker-compose installation from v22 to v23

This guide is for installations deployed with the `docker-compose` project. It lists only what you have to do
by hand; everything else comes with `git pull` and `docker compose up -d`.

## 1. Before you start

1. Take a backup: `scripts/backup.sh`.
2. Note the current commit, to roll back: `git rev-parse HEAD`.
3. Pull the new version of the docker-compose project: `git pull`.

## 2. Check the database

Do this before upgrading, with the v22 version still running. Open a SQL prompt on the api database
(`docker compose exec api_db psql -U django api`, or your own client for an external database).

### Security profiles must only use global IP lists

Security profiles are shared by every organization, so they may only use global IP lists. The v23 upgrade
refuses to start while a security profile uses an organization's IP list. List these rules:

```
SELECT r.id AS rule_id, p.slug AS security_profile, l.slug AS ip_list, o.slug AS organization
FROM iplists_iplistrule r
JOIN networks_securityprofile p ON p.id = r.security_profile_id
JOIN networks_sharedconfig l ON l.id = r.ip_list_config_id
JOIN organizations_organization o ON o.id = l.organization_id
ORDER BY r.id;
```

If it returns rows, remove these lists from their security profile in the Django admin before upgrading.

### Invalid or duplicated VPN keys

The upgrade clears the WireGuard keys that are invalid or used by more than one VPN host. List them:

```
SELECT id, user_id, public_key FROM vpn_wghost
WHERE public_key IS NOT NULL
  AND (public_key !~ '^[A-Za-z0-9+/]{42}[AEIMQUYcgkosw048]=$'
       OR public_key IN (SELECT public_key FROM vpn_wghost GROUP BY public_key HAVING count(*) > 1))
ORDER BY public_key, id;
```

A device whose key is cleared sends it again on its next poll. A duplicated key usually means a cloned device
(same key on two devices): after the upgrade, neither has a VPN connection until it gets a factory reset.

## 3. Update your configuration

Run:

```
scripts/check-config-drift.sh
```

It prints, for each file of `configs/`, how your file differs from what the v23 templates produce. Apply the
changes listed below, then run the script again: the differences left should only be tuning you did on purpose.

### `configs/logger.env`: add `CORS_ALLOWED_ORIGINS`

Add this line, with your domain:

```
CORS_ALLOWED_ORIGINS=https://app.<domain>
```

The v23 logger only accepts the live logs and metrics connections of the dashboard from the origins listed
there. Without this line, the live logs and metrics pages of the dashboard stay empty.

If users open the dashboard from another address too, list every origin, separated by commas, for example
`CORS_ALLOWED_ORIGINS=https://app.example.com,https://dashboard.example.com`.

### `configs/logger.env`: call the api directly (optional)

The logger can now reach the api on the internal network, like the vpn router, instead of going through the
public domain and the proxy. Replace the `API_URL` line with these two lines, with your domain:

```
API_URL=http://api:5000
API_HOST=api.<domain>
```

The previous `API_URL=https://api.<domain>` keeps working; with the new value the logger no longer depends on
public DNS or on the certificate of the proxy.

### `configs/vpnrouter.env`: `API_ENDPOINT` must be plain http

The v23 vpn router only accepts `API_ENDPOINT=http://<host>` and stops at startup otherwise. Keep the template
value, `API_ENDPOINT=http://api:5000`. If the file sets `API_ENDPOINT_CA_CERT_PATH`, remove that line: it is no
longer read.

## 4. Start and verify

```
docker compose pull
docker compose up -d
scripts/wait-for-migrations.sh
```

Then check:

- `https://api.<domain>/health/` reports no error.
- The live logs of an online device show new lines in the dashboard.
