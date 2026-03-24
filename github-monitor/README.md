# GitHub Activity Monitor — n8n Workflow

## What it does
Monitors specified GitHub repositories every 30 minutes. When significant events occur (pushes, releases, issues), sends a formatted Telegram alert with details and a link.

## Use case
- Track competitors' code releases in real time
- Monitor tools you depend on for updates
- Get alerted when important open-source projects ship

## Workflow steps
1. **Trigger**: Every 30 minutes (cron)
2. **Watch**: Checks configured repos via GitHub API
3. **Filter**: Only alerts on Push, Release, and Issues events
4. **Format**: Creates a clean Telegram message with emoji + link
5. **Deliver**: Sends to your Telegram chat

## Required credentials
- n8n (free cloud or self-hosted)
- GitHub Personal Access Token (free — no scope needed for public repos)
- Telegram Bot Token (via @BotFather)

## Estimated setup time
20 minutes.

## Revenue potential
Offer as a monitoring-as-service product to dev teams. Charge $29–99/month to set up and maintain custom repo monitoring for agencies.
