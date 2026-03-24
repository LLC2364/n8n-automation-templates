# Home Assistant Cloud Backup Workflow — n8n Template

## What it does
Every night at 3am, automatically creates a Home Assistant snapshot, waits for it to complete, downloads it, and uploads it to Google Drive — with zero manual intervention. Never lose your smart home config again.

## Use case
- Automated off-site backup for Home Assistant (or any self-hosted system)
- Homelab owners who want redundant backups
- Anyone running critical automation who can't afford data loss

## Workflow steps
1. **Trigger**: Daily at 3am (cron)
2. **Create Snapshot**: Calls Home Assistant API to trigger backup
3. **Wait**: Pauses 2 minutes for snapshot to complete
4. **List**: Finds the latest snapshot slug
5. **Download**: Downloads the .tar backup file
6. **Upload**: Saves to a designated Google Drive folder

## Required credentials
- n8n (free cloud or self-hosted)
- Home Assistant URL + Long-Lived Access Token
- Google Drive API credentials (OAuth2)

## Estimated setup time
45–60 minutes.

## Revenue potential
- Sell as a "homelab backup solution" to Home Assistant community members
- Bundle with setup service ($99–149 for full configuration)
- Target buyers: homelab owners, home automation enthusiasts
