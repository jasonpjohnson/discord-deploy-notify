# Discord Deploy Notify

A lightweight GitHub Action that sends deployment notifications to Discord via webhook. No dependencies, no Node.js runtime - just a clean `curl` + `jq` call.

## Usage

Add to any workflow:

```yaml
- name: Notify Discord
  if: always()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
```

That's it. Success gets a green embed, failure gets red, cancelled gets yellow.

## Setup

### 1. Create a Discord Webhook

1. Open your Discord server
2. Go to **Server Settings > Integrations > Webhooks**
3. Click **New Webhook**
4. Pick the channel for notifications
5. Copy the webhook URL

### 2. Add the Secret

1. Go to your GitHub repo **Settings > Secrets and variables > Actions**
2. Click **New repository secret**
3. Name: `DISCORD_WEBHOOK_URL`
4. Value: paste the webhook URL from step 1

### 3. Add to Your Workflow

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

      # ... your deployment steps ...

      - name: Notify Discord
        if: always()
        uses: jasonpjohnson/discord-deploy-notify@v1
        with:
          webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
          status: ${{ job.status }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `webhook-url` | Yes | - | Discord webhook URL |
| `status` | Yes | - | Job status. Use `${{ job.status }}` |
| `title` | No | Auto-generated | Custom notification title |
| `description` | No | Auto-generated | Custom notification description |
| `color-success` | No | `3066993` (green) | Embed color for success |
| `color-failure` | No | `15158332` (red) | Embed color for failure |
| `color-cancelled` | No | `16776960` (yellow) | Embed color for cancelled |

## Examples

### Basic (recommended)

```yaml
- name: Notify Discord
  if: always()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
```

### Custom title and description

```yaml
- name: Notify Discord
  if: always()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
    title: 'Production Deploy'
    description: 'API server deployed to prod cluster'
```

### Only on failure

```yaml
- name: Notify Discord (failure only)
  if: failure()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: ${{ job.status }}
```

### Separate success and failure messages

```yaml
- name: Discord - Success
  if: success()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: success
    title: 'Ship it!'
    description: 'Everything deployed clean'

- name: Discord - Failure
  if: failure()
  uses: jasonpjohnson/discord-deploy-notify@v1
  with:
    webhook-url: ${{ secrets.DISCORD_WEBHOOK_URL }}
    status: failure
    title: 'Deploy broke'
    description: 'Check the logs'
```

## What the notification looks like

**Success:**
> ✅ **Deployment Successful**
> coach-projector deployment success
> Repository: `jasonpjohnson/coach-projector` | Branch: `main` | Triggered by: jasonpjohnson
> Commit: `a1b2c3d` | Workflow: `Deploy`

**Failure:**
> ❌ **Deployment Failed**
> coach-projector deployment failure
> Repository: `jasonpjohnson/coach-projector` | Branch: `main` | Triggered by: jasonpjohnson
> Commit: `a1b2c3d` | Workflow: `Deploy`

## Secrets Reference

| Secret | Where to get it |
|--------|----------------|
| `DISCORD_WEBHOOK_URL` | Discord Server Settings > Integrations > Webhooks > Copy URL |

You can set this at the **repo level** (Settings > Secrets) or at the **org level** to share across all repos.

## Requirements

- `curl` and `jq` must be available on the runner (both are pre-installed on all GitHub-hosted runners including `ubuntu-latest`, `macos-latest`, and `windows-latest`)

## License

MIT
