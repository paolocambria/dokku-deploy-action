# Dokku Deploy Action (BitleApps)

Composite GitHub Action that pushes a repository to a Dokku app on the BitleApps VPS through Cloudflare Access. Designed for the migration project documented in `bitle-devops-agent/docs/superpowers/plans/2026-04-20-dokku-progressive-migration.md`.

## Example

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: paolocambria/dokku-deploy-action@v1
        with:
          app_name: kineticmilazzo
          ssh_key: ${{ secrets.DOKKU_SSH_KEY }}
          cf_client_id: ${{ secrets.CF_ACCESS_CLIENT_ID }}
          cf_client_secret: ${{ secrets.CF_ACCESS_CLIENT_SECRET }}
          telegram_bot_token: ${{ secrets.TELEGRAM_BOT_TOKEN }}
          telegram_chat_id: ${{ secrets.TELEGRAM_CHAT_ID }}
          kuma_push_url: ${{ secrets.KUMA_DOKKU_KINETICMILAZZO }}
```

## Required repo secrets

| Secret | Value |
|---|---|
| `DOKKU_SSH_KEY` | Private half of the `~/.ssh/dokku_ci` ed25519 keypair registered on Dokku (kept in Bitwarden). |
| `CF_ACCESS_CLIENT_ID` | `devops-agent` Cloudflare Access service-token client ID. |
| `CF_ACCESS_CLIENT_SECRET` | Corresponding service-token secret. |
| `TELEGRAM_BOT_TOKEN` | `@bitleapps_bot` token. Optional. |
| `TELEGRAM_CHAT_ID` | `-5075180134` (BitleApps DevOps). Optional. |
| `KUMA_DOKKU_<APP>` | Uptime Kuma push-monitor URL for this app. Optional. |

## What runs on failure

- Fetches `/usr/local/bin/dokku-fail-report.sh <app>` over SSH → `failure-report.txt`
- Uploads it as a workflow artifact (90-day retention)
- Posts Telegram alert with the last 30 lines
- Notifies Uptime Kuma `down` state

## What runs on success

- Notifies Uptime Kuma `up` with the git SHA in the message
