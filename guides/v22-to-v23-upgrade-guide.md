# Upgrading a docker-compose installation from v22 to v23

This guide is for installations deployed with the `docker-compose` project. It lists only what you have to do
by hand; everything else comes with `git pull` and `docker compose up -d`.

## 1. Before you start

1. Take a backup: `scripts/backup.sh`.
2. Note the current commit, to roll back: `git rev-parse HEAD`.
3. Pull the new version of the docker-compose project: `git pull`.

## 2. Update your configuration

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

## 3. Start and verify

```
docker compose pull
docker compose up -d
scripts/wait-for-migrations.sh
```

Then check:

- `https://api.<domain>/health/` reports no error.
- The live logs of an online device show new lines in the dashboard.
